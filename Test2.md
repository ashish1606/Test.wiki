// Screenshot on failure
if (TestContext.CurrentTestOutcome != UnitTestOutcome.Passed)
{
    var screenshot = Path.Combine(Config.Current.Playwright.ArtifactsDir, "screens",
        $"{Sanitize(TestContext.TestName)}_{browserName}.png");
    await _page.ScreenshotAsync(new PageScreenshotOptions { Path = screenshot, FullPage = true });
    TestArtifacts.AttachFile("Screenshot", screenshot, "image/png");
}

// Trace (if enabled)
if (Config.Current.Playwright.Trace)
{
    var tracePath = Path.Combine(Config.Current.Playwright.ArtifactsDir, "traces",
        $"{Sanitize(TestContext.TestName)}_{browserName}.zip");
    await _context!.Tracing.StopAsync(new TracingStopOptions { Path = tracePath });
    TestArtifacts.AttachFile("Trace", tracePath, "application/zip");
}

// Video (if enabled)
if (Config.Current.Playwright.Video && _page.Video != null)
{
    var videoPath = await _page.Video.PathAsync();
    TestArtifacts.AttachFile("Video", videoPath, "video/webm");
}






using Allure.Net.Commons;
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

        var ctxOpts = new BrowserNewContextOptions();

        if (Config.Current.Playwright.Video)
        {
            ctxOpts.RecordVideoDir = Path.Combine(Config.Current.Playwright.ArtifactsDir, "videos");
        }

        _context = await _browser.NewContextAsync(ctxOpts);
        _page = await _context.NewPageAsync();

        if (Config.Current.Playwright.Trace)
        {
            await _context.Tracing.StartAsync(new TracingStartOptions
            {
                Screenshots = true,
                Snapshots = true,
                Sources = true
            });
        }

        // Start Allure test case
        AllureApi.StartTestCase($"{TestContext.TestName} [{browserName}]");
    }

    [TestCleanup]
    public async Task Teardown()
    {
        var browserName = (string?)TestContext.Properties["browser"] ?? "unknown";

        if (_page != null)
        {
            // ✅ Trace (if enabled)
            if (Config.Current.Playwright.Trace)
            {
                var tracePath = Path.Combine(Config.Current.Playwright.ArtifactsDir, "traces",
                    $"{Sanitize(TestContext.TestName)}_{browserName}.zip");

                await _context!.Tracing.StopAsync(new TracingStopOptions { Path = tracePath });
                AllureApi.AddAttachment("Trace", "application/zip", tracePath);
            }

            // ✅ Screenshot on failure
            if (TestContext.CurrentTestOutcome != UnitTestOutcome.Passed)
            {
                var screenshot = Path.Combine(Config.Current.Playwright.ArtifactsDir, "screens",
                    $"{Sanitize(TestContext.TestName)}_{browserName}.png");

                await _page.ScreenshotAsync(new PageScreenshotOptions { Path = screenshot, FullPage = true });
                AllureApi.AddAttachment("Screenshot", "image/png", screenshot);
            }

            // ✅ Video (if enabled)
            if (Config.Current.Playwright.Video && _page.Video != null)
            {
                var videoPath = await _page.Video.PathAsync();
                AllureApi.AddAttachment("Video", "video/webm", videoPath);
            }
        }

        AllureApi.StopTestCase();

        await _context?.CloseAsync()!;
        await _browser?.CloseAsync()!;
    }
}