using System.Text.Json;
using AventStack.ExtentReports;
using AventStack.ExtentReports.Reporter;
using Microsoft.Playwright;
using Microsoft.VisualStudio.TestTools.UnitTesting;
using System.Runtime.CompilerServices;
using System.Text;

// ---------------- CONFIG CLASS ----------------
public sealed class TestSettings
{
    public required string BaseUrl { get; init; }
    public required string[] Browsers { get; init; }
    public bool Headless { get; init; }
    public int SlowMoMs { get; init; }
    public ViewportConfig Viewport { get; init; } = new();

    public VideoConfig Video { get; init; } = new();
    public TraceConfig Trace { get; init; } = new();
    public ScreenshotConfig Screenshots { get; init; } = new();
    public ReportsConfig Reports { get; init; } = new();

    public sealed class ViewportConfig { public int Width { get; init; } = 1280; public int Height { get; init; } = 800; }
    public sealed class VideoConfig
    {
        public bool Enabled { get; init; }
        public bool RetainOnFailureOnly { get; init; }
        public string Directory { get; init; } = "TestArtifacts/videos";
        public ViewportConfig Size { get; init; } = new() { Width = 1024, Height = 768 };
    }
    public sealed class TraceConfig
    {
        public bool Enabled { get; init; }
        public bool RetainOnFailureOnly { get; init; }
        public string Directory { get; init; } = "TestArtifacts/traces";
    }
    public sealed class ScreenshotConfig
    {
        public bool OnFailure { get; init; }
        public string Directory { get; init; } = "TestArtifacts/screenshots";
    }
    public sealed class ReportsConfig
    {
        public string Directory { get; init; } = "TestArtifacts/reports";
    }

    public static TestSettings Load(string path = "appsettings.json")
    {
        var json = File.ReadAllText(path);
        using var doc = JsonDocument.Parse(json);
        var root = doc.RootElement.GetProperty("TestConfig");
        return JsonSerializer.Deserialize<TestSettings>(root, new JsonSerializerOptions { PropertyNameCaseInsensitive = true })!;
    }
}

// ---------------- EXTENT REPORT MANAGER ----------------
public static class ExtentManager
{
    private static readonly object _lock = new();
    private static ExtentReports? _extent;

    public static ExtentReports GetOrCreate(string reportsDir)
    {
        if (_extent != null) return _extent;

        lock (_lock)
        {
            if (_extent != null) return _extent;

            Directory.CreateDirectory(reportsDir);
            var htmlPath = Path.Combine(reportsDir, $"Run_{DateTime.Now:yyyyMMdd_HHmmss}.html");

            var reporter = new ExtentHtmlReporter(htmlPath);
            reporter.Config.DocumentTitle = "Playwright MSTest Report";
            reporter.Config.ReportName = "Automation Run";

            _extent = new ExtentReports();
            _extent.AttachReporter(reporter);
        }
        return _extent!;
    }
}

// ---------------- BASE TEST ----------------
[TestClass]
public class TestBase
{
    protected static TestSettings Settings = null!;
    protected static ExtentReports Extent = null!;

    protected IPlaywright? _playwright;
    protected IBrowser? _browser;
    protected IBrowserContext? _context;
    protected IPage? _page;
    protected ExtentTest? _testNode;
    private string? _runId;

    public TestContext? TestContext { get; set; }

    [AssemblyInitialize]
    public static void AssemblyInit(TestContext _) 
    {
        Settings = TestSettings.Load();
        Extent = ExtentManager.GetOrCreate(Settings.Reports.Directory);
    }

    [AssemblyCleanup]
    public static void AssemblyCleanup() => Extent.Flush();

    [TestInitialize]
    public async Task TestInitialize()
    {
        _playwright = await Playwright.CreateAsync();
        var browserType = ResolveBrowserType(GetBrowserFromContextOrDefault());

        _browser = await browserType.LaunchAsync(new() { Headless = Settings.Headless, SlowMo = Settings.SlowMoMs });

        _context = await _browser.NewContextAsync(new()
        {
            ViewportSize = new ViewportSize { Width = Settings.Viewport.Width, Height = Settings.Viewport.Height },
            RecordVideoDir = Settings.Video.Enabled ? Path.GetFullPath(Settings.Video.Directory) : null,
            RecordVideoSize = Settings.Video.Enabled
                ? new RecordVideoSize { Width = Settings.Video.Size.Width, Height = Settings.Video.Size.Height }
                : null
        });

        _page = await _context.NewPageAsync();
        _runId = $"{Sanitize(TestContext!.TestName)}_{DateTime.Now:HHmmssfff}_{Guid.NewGuid().ToString()[..6]}";

        if (Settings.Trace.Enabled)
        {
            await _context.Tracing.StartAsync(new() { Screenshots = true, Snapshots = true, Sources = true });
        }

        _testNode = Extent.CreateTest(TestContext!.TestName)
                          .AssignCategory(GetBrowserFromContextOrDefault());
    }

    [TestCleanup]
    public async Task TestCleanup()
    {
        if (_page == null || _context == null) return;
        bool failed = TestContext?.CurrentTestOutcome == UnitTestOutcome.Failed;

        // Screenshot
        if (failed && Settings.Screenshots.OnFailure)
        {
            var path = Path.Combine(Settings.Screenshots.Directory, $"{_runId}.png");
            await _page.ScreenshotAsync(new() { Path = path });
            _testNode?.AddScreenCaptureFromPath(path);
        }

        // Trace
        if (Settings.Trace.Enabled)
        {
            var tracePath = Path.Combine(Settings.Trace.Directory, $"{_runId}.zip");
            await _context.Tracing.StopAsync(new() { Path = tracePath });
            if (!Settings.Trace.RetainOnFailureOnly || failed)
                _testNode?.Info($"Trace: <a href='{tracePath}'>Download Trace</a>");
            else if (!failed && File.Exists(tracePath))
                File.Delete(tracePath);
        }

        // Video
        if (Settings.Video.Enabled)
        {
            try
            {
                var video = await _page.VideoAsync();
                if (video != null)
                {
                    var vidPath = await video.PathAsync();
                    if (File.Exists(vidPath))
                    {
                        var newPath = Path.Combine(Settings.Video.Directory, $"{_runId}.webm");
                        File.Move(vidPath, newPath, true);

                        if (!Settings.Video.RetainOnFailureOnly || failed)
                            _testNode?.Info($"Video: <a href='{newPath}'>Watch</a>");
                        else if (!failed) File.Delete(newPath);
                    }
                }
            }
            catch { }
        }

        // Test outcome
        switch (TestContext?.CurrentTestOutcome)
        {
            case UnitTestOutcome.Passed: _testNode?.Pass("Test passed"); break;
            case UnitTestOutcome.Failed: _testNode?.Fail("Test failed"); break;
            default: _testNode?.Info(TestContext?.CurrentTestOutcome.ToString()); break;
        }

        await _context.CloseAsync();
        await _browser!.CloseAsync();
        _playwright?.Dispose();
    }

    protected async Task NavigateToBaseUrlAsync() =>
        await _page!.GotoAsync(Settings.BaseUrl);

    private string GetBrowserFromContextOrDefault() =>
        TestContext?.Properties.Contains("browser") == true
            ? TestContext!.Properties["browser"]!.ToString()!
            : Settings.Browsers.First();

    private IBrowserType ResolveBrowserType(string browser) =>
        browser.ToLower() switch
        {
            "chromium" => _playwright!.Chromium,
            "firefox" => _playwright!.Firefox,
            "webkit" => _playwright!.Webkit,
            _ => throw new ArgumentException($"Unknown browser: {browser}")
        };

    private static string Sanitize(string name) =>
        string.Concat(name.Select(c => Path.GetInvalidFileNameChars().Contains(c) ? '_' : c));
}

// ---------------- MULTI-BROWSER DATA ----------------
public static class BrowsersData
{
    private static readonly TestSettings Settings = TestSettings.Load();
    public static IEnumerable<object[]> AllBrowsers =>
        Settings.Browsers.Select(b => new object[] { b });
}

// ---------------- SAMPLE TEST ----------------
[TestClass]
public class HomepageTests : TestBase
{
    [TestMethod]
    [DynamicData(nameof(BrowsersData.AllBrowsers), typeof(BrowsersData))]
    public async Task Homepage_HasExpectedHeading(string browser)
    {
        TestContext!.Properties["browser"] = browser;

        await NavigateToBaseUrlAsync();
        var heading = _page!.Locator("h1");
        await Microsoft.Playwright.Assertions.Expect(heading)
              .ToContainTextAsync("Playwright for .NET");
    }
}