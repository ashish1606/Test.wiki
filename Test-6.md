{
  "TestConfig": {
    "BaseUrl": "https://playwright.dev/dotnet",
    "Browsers": [ "chromium", "firefox", "webkit" ],
    "Headless": true,
    "SlowMoMs": 0,
    "Viewport": { "Width": 1280, "Height": 800 },

    "Video": {
      "Enabled": true,
      "RetainOnFailureOnly": true,
      "Directory": "TestArtifacts/videos",
      "Size": { "Width": 1024, "Height": 768 }
    },

    "Trace": {
      "Enabled": true,
      "RetainOnFailureOnly": true,
      "Directory": "TestArtifacts/traces"
    },

    "Screenshots": {
      "OnFailure": true,
      "Directory": "TestArtifacts/screenshots"
    },

    "Reports": {
      "Directory": "TestArtifacts/reports"
    }
  }
}