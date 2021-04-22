# Deep and Universal Links

Experiences are hosted at and ultimately identifiable by a web link (a URL), sometimes referred to as universal links or associated domains. Such links are fully qualified web links with `https` schemes.

Judo can also be used with deep links, which are links with a custom scheme (a URI), and are not web links.  They are usually used for routing the user between different areas within the same iOS app, particularly because using the typical method of using `UIApplication.shared.open()` to open a web (universal) link within the same app will always present a Safari window rather than arriving back at the Application and Scene delegate for the application to handle as it well. As such, we recommend adding a simple "shim" deep link handler for opening Experiences in your app to give other systems (such as a CMS) in your app a way to link directly to Experiences, discussed below.

## General Setup

You will have received a Judo universal link domain from us when setting up your account (such as `myapp.judo.app`, which will be used below as an example). You will need to set up your app to open such links, and then present that URL with the ExperienceViewController.

For the deep links, you should decide on a URI scheme for your "shim" deep links (if you do not already have one), and ensure it is added to the URL types section in under the Info pane in your Target.  The format of these links is up to you, but we recommend something like the following:

    myapp://presentExperience?url=https%3A//myapp.judo.app/a-experience-slug
    
Again, the purpose of these "shim" deep links is to allow other parts of your app (such as a CMS) to link directly to Experiences without ending up presenting a Safari instance.

If you are using a custom URL routing framework, library, or already have your own bespoke URL routing system in your app, the structure you configure should look something like this:

* `https` univeral links with a host myapp.judo.app → present JudoViewController(url:)

* custom scheme deep links with a `url` query parameter → present ExperienceViewController(url:)

Continue below for setting up these handlers using the standard iOS infrastructure.

### Configure Links in iOS Project Settings

#### For Universal Links:

1. Add (or ensure you already have) the Associated Domain entitlement;
2. In the Associated Domains list, add your Judo domain you received from Judo (using the `applinks` prefix).

![Associated Domains Config](images/associated-domains-config.png)

**Note**: the server-side configuration is handled for you by the Judo server.

#### For the shim Deep Links:

Add (or ensure you already have) the URL type for the deep link scheme you selected (note that you did not receive this scheme from Judo; this is up to you):

![URL Types Config](images/url-types-config.png)

## Scenes

If your app is opted into the newer Scenes system, then you will want to integrate (merging as needed with any existing code) the needed link handlers into your Scene Delegate:

`willConnectTo` handler, needed for universal links (all cases) and deep links (launching from cold):

```swift
func scene(_ scene: UIScene, willConnectTo session: UISceneSession, options connectionOptions: UIScene.ConnectionOptions) {
    // handle universal links.
    if let userActivity = connectionOptions.userActivities.first,
        userActivity.activityType == NSUserActivityTypeBrowsingWeb,
        let incomingURL = userActivity.webpageURL,
        let components = NSURLComponents(url: incomingURL, resolvingAgainstBaseURL: true),
        components.host == "myapp.judo.app" {
        
        // open the Experience:
        let experienceViewController = ExperienceViewController(url: incomingURL)
        // present on top of the view controller you already have configured (eg. in a storyboard):
        DispatchQueue.main.async {
            self.window?.rootViewController?.present(experienceViewController, animated: true)
        }
    }
    
    // handle deep link (when app starting from cold).
    if let urlContext = connectionOptions.urlContexts.first, let components = NSURLComponents(url: urlContext.url, resolvingAgainstBaseURL: true), components.scheme == "myapp", components.host == "openExperience", let experienceURLString = components.queryItems?.first(where: { $0.name == "url" })?.value, let experienceURL = URL(string: experienceURLString) {
        
        // open the Experience:
        let experienceViewController = ExperienceViewController(url: experienceURL)
        // present on top of the view controller you already have configured (eg. in a storyboard):
        DispatchQueue.main.async {
            self.window!.rootViewController!.present(experienceViewController, animated: false)
        }
    }
}
```

`openURLContexts` handler, needed for handling deep links when app is already open:
```swift
func scene(_ scene: UIScene, openURLContexts URLContexts: Set<UIOpenURLContext>) {
    // handle deep link if app already open.
    if let urlContext = URLContexts.first, let components = NSURLComponents(url: urlContext.url, resolvingAgainstBaseURL: true), components.scheme == "myapp", components.host == "openExperience", let experienceURLString = components.queryItems?.first(where: { $0.name == "url" })?.value, let experienceURL = URL(string: experienceURLString) {
        
        let experienceViewController = ExperienceViewController(url: experienceURL)
        
        self.window?.rootViewController?.present(experienceViewController, animated: false)
    }
}
```

## AppDelegate

If your app has not yet adopted Scenes, then you will want to integrate (merging as needed) the following link handlers into your Application Delegate:

For universal links:
```swift
func application(_ application: UIApplication, continue userActivity: NSUserActivity, restorationHandler: @escaping ([UIUserActivityRestoring]?) -> Void) -> Bool {
    // handle universal links.
    if userActivity.activityType == NSUserActivityTypeBrowsingWeb,
        let incomingURL = userActivity.webpageURL,
        let components = NSURLComponents(url: incomingURL, resolvingAgainstBaseURL: true),
        components.host == "myapp.judo.app" {
        
        // open the Experience:
        let experienceViewController = ExperienceViewController(url: incomingURL)
        // present on top of the view controller you already have configured (eg. in a storyboard):
        DispatchQueue.main.async {
            self.window?.rootViewController?.present(experienceViewController, animated: true)
        }
        return true
    }
    return false
}
```

For deep links:
```swift
func application(_ app: UIApplication, open url: URL, options: [UIApplication.OpenURLOptionsKey : Any] = [:]) -> Bool {
    if let components = NSURLComponents(url: url, resolvingAgainstBaseURL: true), components.scheme == "myapp", components.host == "openExperience", let experienceURLString = components.queryItems?.first(where: { $0.name == "url" })?.value, let experienceURL = URL(string: experienceURLString) {
        
        // open the Experience:
        let experienceViewController = ExperienceViewController(url: experienceURL)
        // present on top of the view controller you already have configured (eg. in a storyboard):
        DispatchQueue.main.async {
            self.window!.rootViewController!.present(experienceViewController, animated: false)
        }
        return true
    }
    return false
}
```

## Futher Reading

For Universal Links:

[Apple Developer - Supporting Universal Links in your App](https://developer.apple.com/documentation/xcode/allowing_apps_and_websites_to_link_to_your_content/supporting_universal_links_in_your_app)

For Deep Links:

[Apple Developer - Defining a Custom URL Scheme for Your App](https://developer.apple.com/documentation/xcode/allowing_apps_and_websites_to_link_to_your_content/defining_a_custom_url_scheme_for_your_app)

