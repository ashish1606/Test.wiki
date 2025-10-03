
{
  "Playwright": {
    "Browsers": [ "chromium", "firefox", "webkit" ],
    "Headless": true,
    "ArtifactsDir": "artifacts",
    "BaseUrl": "https://playwright.dev",
    "Trace": true,
    "Video": true
  }
}

<RunSettings>
  <RunConfiguration>
    <MaxCpuCount>0</MaxCpuCount>
    <ResultsDirectory>TestResults</ResultsDirectory>
  </RunConfiguration>
  <MSTest>
    <Parallelize>
      <Workers>0</Workers>
      <Scope>MethodLevel</Scope>
    </Parallelize>
  </MSTest>
</RunSettings>


{
  "allure": {
    "directory": "allure-results"
  }
}

using System.Text.Json;

namespace PlaywrightMSTestAllure.Framework;

public static class Config
{
    public static Settings Current { get; private set; } = null!;

    public static void Load(string path = "appsettings.json")
    {
        var json = File.ReadAllText(path);
        Current = JsonSerializer.Deserialize<Settings>(json)!;
    }
}

public class Settings
{
    public PlaywrightSection Playwright { get; set; } = new();

    public class PlaywrightSection
    {
        public string[] Browsers { get; set; } = Array.Empty<string>();
        public bool Headless { get; set; } = true;
        public string ArtifactsDir { get; set; } = "artifacts";
        public string BaseUrl { get; set; } = "";
        public bool Trace { get; set; } = true;
        public bool Video { get; set; } = true;
    }
}


using Allure.Commons;

namespace PlaywrightMSTestAllure.Framework;

public static class TestArtifacts
{
    public static void AttachFile(string name, string path, string mime)
    {
        if (File.Exists(path))
            AllureLifecycle.Instance.AddAttachment(name, mime, path);
    }

    public static string Sanitize(string input)
    {
        return string.Concat(input.Select(ch =>
            Path.GetInvalidFileNameChars().Contains(ch) ? '_' : ch));
    }
}


using Allure.Commons;
using Microsoft.Playwright;
using Microsoft.VisualStudio.TestTools.UnitTesting;
using static PlaywrightMSTestAllure.Framework.TestArtifacts;

namespace PlaywrightMSTestAllure.Framework;

[TestClass]
public class BaseTest
{
    protected static IPlaywright? _playwright;
    protected IBrowser? _browser;
    protected IBrowserContext? _context;
    protected IPage? _page;
    public TestContext TestContext { get; set; } = null!;

    [AssemblyInitialize]
    public static async Task AssemblyInit(TestContext _)
    {
        Config.Load("appsettings.json");
        _playwright = await Playwright.CreateAsync();

        var dir = Config.Current.Playwright.ArtifactsDir;
        Directory.CreateDirectory(Path.Combine(dir, "screens"));
        Directory.CreateDirectory(Path.Combine(dir, "videos"));
        Directory.CreateDirectory(Path.Combine(dir, "traces"));
    }

    [AssemblyCleanup]
    public static void AssemblyCleanup() => _playwright?.Dispose();

    [TestInitialize]
    public async Task Setup()
    {
        var browserName = (string?)TestContext.Properties["browser"] 
                          ?? Config.Current.Playwright.Browsers.First();

        IBrowserType bt = browserName.ToLowerInvariant() switch
        {
            "chromium" => _playwright!.Chromium,
            "firefox"  => _playwright!.Firefox,
            "webkit"   => _playwright!.Webkit,
            _ => throw new ArgumentException($"Unknown browser: {browserName}")
        };

        _browser = await bt.LaunchAsync(new BrowserTypeLaunchOptions
        {
            Headless = Config.Current.Playwright.Headless
        });

        var contextOptions = new BrowserNewContextOptions();

        // ✅ Video conditional
        if (Config.Current.Playwright.Video)
        {
            contextOptions.RecordVideoDir = Path.Combine(Config.Current.Playwright.ArtifactsDir, "videos");
        }

        _context = await _browser.NewContextAsync(contextOptions);
        _page = await _context.NewPageAsync();

        // ✅ Trace conditional
        if (Config.Current.Playwright.Trace)
        {
            await _context.Tracing.StartAsync(new TracingStartOptions
            {
                Screenshots = true,
                Snapshots = true,
                Sources = true
            });
        }

        AllureLifecycle.Instance.StartTestCase($"{TestContext.TestName} [{browserName}]");
        AllureLifecycle.Instance.UpdateTestCase(tc =>
        {
            tc.name = $"{TestContext.TestName} [{browserName}]";
            tc.fullName = $"{TestContext.FullyQualifiedTestClassName}.{TestContext.TestName}[{browserName}]";
        });
    }

    [TestCleanup]
    public async Task Teardown()
    {
        var browserName = (string?)TestContext.Properties["browser"] ?? "unknown";

        if (_page != null)
        {
            // ✅ Trace conditional
            if (Config.Current.Playwright.Trace)
            {
                var tracePath = Path.Combine(Config.Current.Playwright.ArtifactsDir, "traces",
                    $"{Sanitize(TestContext.TestName)}_{browserName}.zip");

                await _context!.Tracing.StopAsync(new TracingStopOptions { Path = tracePath });
                AttachFile("Trace", tracePath, "application/zip");
            }

            // Screenshot on failure
            if (TestContext.CurrentTestOutcome != UnitTestOutcome.Passed)
            {
                var screenshot = Path.Combine(Config.Current.Playwright.ArtifactsDir, "screens",
                    $"{Sanitize(TestContext.TestName)}_{browserName}.png");

                await _page.ScreenshotAsync(new PageScreenshotOptions { Path = screenshot, FullPage = true });
                AttachFile("Screenshot", screenshot, "image/png");
            }

            // ✅ Video conditional
            if (Config.Current.Playwright.Video && _page.Video != null)
            {
                var videoPath = await _page.Video.PathAsync();
                AttachFile("Video", videoPath, "video/webm");
            }
        }

        AllureLifecycle.Instance.StopTestCase();
        AllureLifecycle.Instance.WriteTestCase();

        await _context?.CloseAsync()!;
        await _browser?.CloseAsync()!;
    }
}



using Microsoft.VisualStudio.TestTools.UnitTesting;
using PlaywrightMSTestAllure.Framework;

namespace PlaywrightMSTestAllure.Tests;

[TestClass]
public class SampleTests : BaseTest
{
    public static IEnumerable<object[]> Browsers =>
        Config.Current.Playwright.Browsers.Select(b => new object[] { b });

    [DataTestMethod]
    [DynamicData(nameof(Browsers))]
    public async Task Homepage_Title_ShouldContain_Playwright(string browser)
    {
        TestContext.Properties["browser"] = browser;

        await _page!.GotoAsync(Config.Current.Playwright.BaseUrl);
        var title = await _page.TitleAsync();

        StringAssert.Contains(title, "Playwright");
    }
}


