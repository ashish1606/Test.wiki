using Microsoft.Playwright;
using System;
using System.Threading.Tasks;

class Program
{
    public static async Task Main()
    {
        var caps = new Dictionary<string, object>
        {
            ["browser"] = "chrome",
            ["browser_version"] = "latest",
            ["os"] = "osx",
            ["os_version"] = "ventura",
            ["name"] = "Playwright C# Sample Test",
            ["build"] = "Playwright C# BrowserStack Build",
            ["browserstack.username"] = "YOUR_USERNAME",
            ["browserstack.accessKey"] = "YOUR_ACCESS_KEY"
        };

        var launchOptions = new BrowserTypeLaunchOptions
        {
            Args = new[] { "--start-maximized" },
            Channel = "chrome"
        };

        var playwright = await Playwright.CreateAsync();
        var browser = await playwright.Chromium.ConnectAsync(
            $"wss://cdp.browserstack.com/playwright?caps={System.Text.Json.JsonSerializer.Serialize(caps)}"
        );

        var page = await browser.NewPageAsync();
        try
        {
            await page.GotoAsync("https://www.example.com");
            await page.Locator("h1").IsVisibleAsync();

            // Mark as passed
            await page.EvaluateAsync(@"() => {
                return browserstack_executor({
                    'action': 'setSessionStatus',
                    'arguments': {
                        'status': 'passed',
                        'reason': 'H1 element found successfully'
                    }
                });
            }");
        }
        catch (Exception ex)
        {
            // Mark as failed
            await page.EvaluateAsync($@"() => {{
                return browserstack_executor({{
                    'action': 'setSessionStatus',
                    'arguments': {{
                        'status': 'failed',
                        'reason': 'Test failed: {ex.Message}'
                    }}
                }});
            }}");
        }
        finally
        {
            await browser.CloseAsync();
        }
    }
}