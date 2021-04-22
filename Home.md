# Installation and Initialization

The Clip SDK allows you to present Clips in your iOS mobile app. It supports using push-driven automatic sync in order to ensure that Clips are available instantly (and when offline).

While the SDK may be linked with apps that have a target (minimum iOS SDK API level) of iOS 11, Clip content can only be displayed on iOS 13 and greater.

You need your app's Clip Access Token (found at the [Clip web interface](https://www.clip.app/login)).  You will need to configure (if your team has not done so already) an iOS in the Clip settings. Once you have done so, there you will find the app's Access Token.

You will also need at least once Domain configured in the Clip settings as well. These domains are subdomains within the `.clip.app` top-level domain.

## Install the SDK

The recommended way to install the Clip SDK is with SwiftPM.

To add the dependency to your project using Xcode (12 or later assumed), choose File -> Swift Packages -> Add Package Dependency, and type the URL to this repository into the search field:

    https://github.com/clip/clip-ios

In this next prompt, you will be able to choose the default SwiftPM update policy. The Clip SDK uses the standard semver versioning strategy, so the default of "up to next major" is recommended.  Leave the settings at their defaults and press Next.

It will prompt you to select which Clip products to add to your app target.  Make sure you select both ClipModel and ClipSDK, and press Next.

Once you have completed the SwiftPM installation flow, the SDK has been installed, and what remains now to is to complete configuring and integrating it.

## Initialize the SDK

For the next steps you will need your Access Token (discussed above) and an App Domain. Note that Clip supports multiple domains.

In your AppDelegate's `didFinishLaunchingWithOptions` template method, add the following lines (you will need `import ClipSDK` to import the SDK's main module):

```swift
// Initialize the Clip SDK itself.
ClipManager.initialize(accessToken: "<ACCESS TOKEN HERE>", domains: "<APP-DOMAIN-HERE>")
// Request that Clip perform a sync on start. This is asynchronous, and in the event of no pending updates will consist of only a small, single HTTP request.
ClipManager.sharedInstance.performSync())

// TODO: move this to a Background Fetch document.

// Register a BGTask to enable Clip to participate in the iOS Background Fetch feature. This means that the Clip SDK, when the end user's device is plugged into power and network, can opportunistically sync.
ClipManager.sharedInstance.registerAppRefreshTask(taskIdentifier: "app.clip.background.refresh")
```

## Troubleshooting

If the `CLIP_VERBOSE` environment variable is set to 1 (you can do so in your Target's Scheme in Xcode), the Clip SDK will log additional information about its behaviour.

---

Continue to [Setting up Remote Notification Sync](Remote-Notification-Sync).

