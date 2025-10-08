using Microsoft.Playwright;
using NUnit.Framework;
using System;
using System.IO;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Text;
using System.Threading.Tasks;
using Newtonsoft.Json.Linq;

namespace PlaywrightBrowserStackImplementation
{
    public class BaseTest
    {
        protected IPlaywright playwright;
        protected IBrowser browser;
        protected IBrowserContext context;
        protected IPage page;
        private string browserStackSessionId;

        protected string screenshotsDirectory = "Screenshots";
        protected string testName => TestContext.CurrentContext.Test.Name;
        protected string timeStamp => DateTime.Now.ToString("yyyyMMdd_HHmmss");

        [SetUp]
        public async Task Setup()
        {
            playwright = await Playwright.CreateAsync();

            // Build BrowserStack caps dynamically
            var caps = new
            {
                browser = "chrome",
                browser_version = "latest",
                os = "Windows",
                os_version = "11",
                build = "Playwright C# NUnit Build",
                name = testName
            };

            string capsJson = System.Text.Json.JsonSerializer.Serialize(caps);
            string wsEndpoint = $"wss://cdp.browserstack.com/playwright?caps={capsJson}";

            // Connect to BrowserStack (remote browser)
            browser = await playwright.Chromium.ConnectAsync(wsEndpoint);
            context = await browser.NewContextAsync();
            page = await context.NewPageAsync();

            // ✅ Get the BrowserStack session ID dynamically
            try
            {
                string sessionJson = await page.EvaluateAsync<string>(
                    @"() => { return JSON.stringify({ 'browserstack_executor': { 'action': 'getSessionDetails' } }); }"
                );

                // The evaluate call returns a JSON string — parse it
                var parsed = JObject.Parse(sessionJson);
                browserStackSessionId = parsed["id"]?.ToString();
                Console.WriteLine($"[BrowserStack] Session ID detected: {browserStackSessionId}");
            }
            catch (Exception ex)
            {
                Console.WriteLine($"[WARN] Could not retrieve BrowserStack session ID: {ex.Message}");
            }
        }

        [TearDown]
        public async Task TearDown()
        {
            try
            {
                string status = TestContext.CurrentContext.Result.Outcome.Status ==
                                NUnit.Framework.Interfaces.TestStatus.Passed
                                ? "passed" : "failed";
                string reason = TestContext.CurrentContext.Result.Message ?? "Test Completed";

                // Capture screenshot if failed
                if (TestContext.CurrentContext.Result.Outcome.Status ==
                    NUnit.Framework.Interfaces.TestStatus.Failed)
                {
                    string screenPath = Path.Combine(screenshotsDirectory, testName, $"{timeStamp}.png");
                    Directory.CreateDirectory(Path.GetDirectoryName(screenPath));
                    await page.ScreenshotAsync(new PageScreenshotOptions { Path = screenPath });
                    Console.WriteLine($"[INFO] Screenshot saved: {screenPath}");
                }

                // ✅ Update BrowserStack session via REST API
                string username = Environment.GetEnvironmentVariable("BROWSERSTACK_USERNAME");
                string accessKey = Environment.GetEnvironmentVariable("BROWSERSTACK_ACCESS_KEY");

                if (!string.IsNullOrEmpty(browserStackSessionId) &&
                    !string.IsNullOrEmpty(username) &&
                    !string.IsNullOrEmpty(accessKey))
                {
                    await UpdateBrowserStackSessionStatus(username, accessKey,
                        browserStackSessionId, status, reason);
                }
                else
                {
                    Console.WriteLine("[WARN] Missing BrowserStack credentials or session ID.");
                }

                // Wait for BrowserStack to finalize logs/videos
                await Task.Delay(3000);
            }
            catch (Exception ex)
            {
                Console.WriteLine($"[ERROR] TearDown exception: {ex}");
            }
        }

        [OneTimeTearDown]
        public void GlobalTeardown()
        {
            playwright?.Dispose();
            Console.WriteLine("Playwright disposed successfully.");
        }

        private static async Task UpdateBrowserStackSessionStatus(
            string username, string accessKey, string sessionId, string status, string reason)
        {
            using var client = new HttpClient();
            var auth = Convert.ToBase64String(Encoding.ASCII.GetBytes($"{username}:{accessKey}"));
            client.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Basic", auth);

            var json = $"{{\"status\": \"{status}\", \"reason\": \"{reason}\"}}";
            var content = new StringContent(json, Encoding.UTF8, "application/json");

            var response = await client.PutAsync(
                $"https://api.browserstack.com/automate/sessions/{sessionId}.json",
                content);

            var body = await response.Content.ReadAsStringAsync();
            Console.WriteLine($"[BrowserStack] Session update response: {response.StatusCode} {body}");
        }
    }
}