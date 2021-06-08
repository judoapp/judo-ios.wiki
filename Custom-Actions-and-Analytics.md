# Custom Actions and Analytics Integrations

The Judo SDK emits two notifications you can subscribe to, 'Screen Viewed' and 'Action Received'. These can be used for several different tasks, namely integrating with your own Analytics tooling, and for handling the Custom action type that can be set on a Layer (ie., a button) in an experience.

The Judo SDK broadcasts them onto iOS' Notification Center, with references to the SDK's model objects, and also references to the SDK's view controllers.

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

## Action Received

The Action Tapped notification is emitted from whenever any action is tapped. It can be used for implementing Custom action behaviour, and/or for integration into your own analytics tooling.

The NSNotification object's [userInfo property](https://developer.apple.com/documentation/foundation/nsnotification/1409222-userinfo) contains the following fields:

- `experience`: a JudoModel.Experience object
- `screen`: a JudoModel.Screen object
- `node`: the layer node with an action that was activated/tapped
- `data`: the data context (the data visible to node that was activated/tapped)
- `screenViewController`: the JudoSDK.ScreenViewController that is presenting the screen
- `experienceViewController` the underlying JudoSDK.ExperienceViewController

Note that you need to store the observer 'chit' NSObject returned by `addObserver()` at a scope that will retain it for the duration you desire to have the observer active.

### Sample

```swift
observerChit = NotificationCenter.default.addObserver(forName: Judo.didReceiveActionNotification, object: nil, queue: nil) { notification in
    print(
        "Judo Action Tapped",
        "Experience ID:", (notification.userInfo!["experience"] as? JudoModel.Experience)?.id ?? "<nil>",
        "Experience Name:", (notification.userInfo!["experience"] as? JudoModel.Experience)?.name ?? "<nil>",
        ", Screen ID:", (notification.userInfo!["screen"] as? JudoModel.Screen)?.id ?? "<nil>",
        ", Screen Name:", (notification.userInfo!["screen"] as? JudoModel.Screen)?.name ?? "<nil>",
        ", Node ID:", (notification.userInfo!["node"] as? JudoModel.Node)?.id ?? "<nil>",
        ", Node Name:", (notification.userInfo!["node"] as? JudoModel.Node)?.name ?? "<nil>",
        ", Data:", notification.userInfo!["data"] as? [String: AnyHashable] ?? "<nil>",
        ", ScreenViewController instance", notification.userInfo!["screenViewController"] as? ScreenViewController as Any,
        ", ExperienceViewController instance", notification.userInfo!["experienceViewController"] as? ExperienceViewController as Any
    )
}
```
