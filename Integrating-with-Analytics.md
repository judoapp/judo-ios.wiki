# Custom Actions and Analytics Integrations

The Judo SDK a notification you can subscribe to, 'Screen Viewed'. This is primarily useful for integrating with your own (or second-party) analytics tooling separate from Judo's own analytics features.

The Judo SDK broadcasts it onto iOS' Notification Center, with references to the SDK's model objects, and also references to the SDK's view controllers.

For more information about the Notification Center, see the [Apple Documentation](https://developer.apple.com/documentation/foundation/notificationcenter).

## Screen Viewed Notification

The Screen Viewed notification is emitted from whenever an Experience Screen is presented or navigated to.

Note that you need to store the observer 'chit' NSObject returned by `addObserver()` at a scope that will retain it for the duration you desire to have the observer active.

The NSNotification object's [userInfo property](https://developer.apple.com/documentation/foundation/nsnotification/1409222-userinfo) contains the following fields:

- `experience`: a JudoModel.Experience object
- `screen`: a JudoModel.Screen object
- `data`: the data context (the data visible to the node with an action that launched this screen)
- `screenViewController`: the JudoSDK.ScreenViewController that is presenting the screen
- `experienceViewController` the underlying JudoSDK.ExperienceViewController

### Sample Code

```swift
observerChit = NotificationCenter.default.addObserver(forName: Judo.didViewScreenNotification, object: nil, queue: nil) { notification in
    print(
        "Judo Screen Viewed",
        "Experience ID:", (notification.userInfo!["experience"] as? JudoModel.Experience)?.id ?? "<nil>",
        ", Experience Name:", (notification.userInfo!["experience"] as? JudoModel.Experience)?.name ?? "<nil>",
        ", Screen ID:", (notification.userInfo!["screen"] as? JudoModel.Screen)?.id ?? "<nil>",
        ", Screen Name:", (notification.userInfo!["screen"] as? JudoModel.Screen)?.name ?? "<nil>",
        ", Data:", notification.userInfo!["data"] as? [String: AnyHashable] ?? "<nil>",
        ", ScreenViewController instance", notification.userInfo!["screenViewController"] as? ScreenViewController as Any,
        ", ExperienceViewController instance", notification.userInfo!["experienceViewController"] as? ExperienceViewController as Any
    )
}
```

