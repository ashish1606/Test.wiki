// ============================================================================
// Complete Playwright + xUnit + Allure Framework (C# .NET 8)
// Author: ChatGPT GPT-5
// ============================================================================

using System;
using System.IO;
using System.Xml;
using System.Text;
using System.Threading;
using System.Threading.Tasks;
using System.Collections.Generic;
using Xunit;
using Xunit.Abstractions;
using Xunit.Sdk;
using Microsoft.Playwright;
using Allure.Commons;
using Allure.Xunit.Attributes;

// ============================================================================
// Helpers
// ============================================================================

public static class TestContext
{
    private static readonly Dictionary<string, string> _parameters = new();

    static TestContext()
    {
        var runsettingsPath = "PlaywrightXUnitAllureFramework.runsettings";
        if (File.Exists(runsettingsPath))
        {
            var doc = new XmlDocument();
            doc.Load(runsettingsPath);
            foreach (XmlNode node in doc.SelectNodes("//TestRunParameters/Parameter")!)
            {
                var name = node.Attributes?["name"]?.Value;
                var value = node.Attributes?["value"]?.Value;
                if (name != null && value != null)
                    _parameters[name] = value;
            }
        }
    }

    public static string GetParameter(string name, string defaultValue)
        => _parameters.TryGetValue(name, out var val) ? val : defaultValue;
}

public static class AllureEnvironmentHelper
{
    private const string AllureResultsDir = "bin/Debug/net8.0/allure-results";

    public static void GenerateEnvironmentFile()
    {
        Directory.CreateDirectory(AllureResultsDir);

        var sb = new StringBuilder();
        sb.AppendLine($"Browser={TestContext.GetParameter("Browser", "chromium")}");
        sb.AppendLine($"BaseUrl={TestContext.GetParameter("BaseUrl", "https://playwright.dev")}");
        sb.AppendLine($"Headless={TestContext.GetParameter("Headless", "true")}");
        sb.AppendLine($"SlowMo={TestContext.GetParameter("SlowMo", "0")}");
        sb.AppendLine($"RecordVideo={TestContext.GetParameter("RecordVideo", "true")}");
        sb.AppendLine($"TraceEnabled={TestContext.GetParameter("Trace", "true")}");
        sb.AppendLine($"ExecutionDate={DateTime.UtcNow:yyyy-MM-dd HH:mm:ss} UTC");
        sb.AppendLine($"OS={Environment.OSVersion}");
        sb.AppendLine($"MachineName={Environment.MachineName}");
        sb.AppendLine($"User={Environment.UserName}");

        File.WriteAllText(Path.Combine(AllureResultsDir, "environment.properties"), sb.ToString());
    }
}

// ============================================================================
// Fixtures
// ============================================================================

[CollectionDefinition("TestSuite")]
public class TestSuiteCollection : ICollectionFixture<TestSuiteFixture> { }

public class TestSuiteFixture
{
    public TestSuiteFixture()
    {
        AllureEnvironmentHelper.GenerateEnvironmentFile();
    }
}

public class PlaywrightFixture
{
    public IPlaywright Playwright { get; private set; } = null!;
    public IBrowser Browser { get; private set; } = null!;
    public IPage? LastPage { get; private set; }

    public string BrowserType => TestContext.GetParameter("Browser", "chromium");
    public bool Headless => bool.Parse(TestContext.GetParameter("Headless", "true"));
    public int SlowMo => int.Parse(TestContext.GetParameter("SlowMo", "0"));
    public bool RecordVideo => bool.Parse(TestContext.GetParameter("RecordVideo", "true"));
    public bool EnableTrace => bool.Parse(TestContext.GetParameter("Trace", "true"));
    public string BaseUrl => TestContext.GetParameter("BaseUrl", "https://playwright.dev");

    public async Task<IPage> CreateNewPageAsync(string testName)
    {
        Playwright ??= await Microsoft.Playwright.Playwright.CreateAsync();

        Browser ??= BrowserType switch
        {
            "firefox" => await Playwright.Firefox.LaunchAsync(new() { Headless = Headless, SlowMo = SlowMo }),
            "webkit" => await Playwright.Webkit.LaunchAsync(new() { Headless = Headless, SlowMo = SlowMo }),
            _ => await Playwright.Chromium.LaunchAsync(new() { Headless = Headless, SlowMo = SlowMo }),
        };

        var contextOptions = new BrowserNewContextOptions
        {
            RecordVideoDir = RecordVideo ? Path.Combine("videos", testName) : null
        };

        var context = await Browser.NewContextAsync(contextOptions);

        if (EnableTrace)
        {
            await context.Tracing.StartAsync(new()
            {
                Screenshots = true,
                Snapshots = true,
                Sources = true
            });
        }

        var page = await context.NewPageAsync();
        LastPage = page;
        return page;
    }

    public async Task DisposeContextAsync(IBrowserContext context, string testName)
    {
        if (EnableTrace)
        {
            Directory.CreateDirectory("traces");
            await context.Tracing.StopAsync(new()
            {
                Path = Path.Combine("traces", $"{testName}-trace.zip")
            });
        }

        await context.CloseAsync();
    }
}

// ============================================================================
// Hooks
// ============================================================================

public class AllureHooks : XunitTestCaseRunner
{
    public AllureHooks(IXunitTestCase testCase, string displayName, string skipReason,
        object[] constructorArguments, object[] testMethodArguments,
        IMessageBus messageBus, ExceptionAggregator aggregator,
        CancellationTokenSource cancellationTokenSource)
        : base(testCase, displayName, skipReason, constructorArguments, testMethodArguments,
              messageBus, aggregator, cancellationTokenSource)
    { }

    protected override async Task<RunSummary> RunTestAsync()
    {
        var summary = await base.RunTestAsync();
        var testName = DisplayName.Replace(" ", "_");
        var allure = AllureLifecycle.Instance;

        try
        {
            if (summary.Failed > 0 && constructorArguments != null)
            {
                foreach (var arg in constructorArguments)
                {
                    if (arg is PlaywrightFixture fixture && fixture.LastPage != null)
                    {
                        var page = fixture.LastPage;

                        Directory.CreateDirectory("screenshots");
                        var screenshotPath = Path.Combine("screenshots", $"{testName}.png");
                        await page.ScreenshotAsync(new() { Path = screenshotPath, FullPage = true });
                        allure.AddAttachment("Screenshot", "image/png", screenshotPath);

                        if (page.Video != null)
                        {
                            var videoPath = await page.Video.PathAsync();
                            allure.AddAttachment("Video", "video/webm", videoPath);
                        }

                        var tracePath = Path.Combine("traces", $"{testName}-trace.zip");
                        if (File.Exists(tracePath))
                            allure.AddAttachment("Trace", "application/zip", tracePath);
                    }
                }
            }
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Attachment hook error: {ex.Message}");
        }

        return summary;
    }
}

[XunitTestCaseDiscoverer("Xunit.Sdk.FactDiscoverer", "xunit.execution.{Platform}")]
public class AllureTestCaseAttribute : FactAttribute { }

public class AllureTestCaseDiscoverer : FactDiscoverer
{
    public AllureTestCaseDiscoverer(IMessageSink diagnosticMessageSink)
        : base(diagnosticMessageSink) { }

    protected override IXunitTestCase CreateTestCase(ITestFrameworkDiscoveryOptions discoveryOptions,
                                                     ITestMethod testMethod,
                                                     IAttributeInfo factAttribute)
    {
        return new XunitTestCaseWithRunner<AllureHooks>(DiagnosticMessageSink,
            discoveryOptions.MethodDisplayOrDefault(), TestMethodDisplayOptions.None, testMethod);
    }
}

// ============================================================================
// Example Test
// ============================================================================

[Collection("TestSuite")]
public class ExampleTests
{
    private readonly PlaywrightFixture _fixture = new();

    [AllureXunit(DisplayName = "Verify Playwright Home Page Title")]
    [AllureOwner("QA Team")]
    [AllureSuite("Smoke Tests")]
    [AllureTestCase]
    public async Task Verify_Playwright_Title()
    {
        string testName = nameof(Verify_Playwright_Title);
        var page = await _fixture.CreateNewPageAsync(testName);
        var context = page.Context;

        await page.GotoAsync(_fixture.BaseUrl);
        var title = await page.TitleAsync();
        Assert.Contains("Playwright", title);

        await _fixture.DisposeContextAsync(context, testName);
    }
}