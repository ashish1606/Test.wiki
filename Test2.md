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