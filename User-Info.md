# User Info

Your app can expose custom information that is then made available in Experiences.   These properties can be used to personalize text copy and dynamic URLs (Actions, Images, WebViews, Media players, and even nested Data Sources) within a Judo experience, enabling many personalization integrations with other systems.

## Usage

On the `Judo.sharedInstance` singleton, there is a settable `userInfo` property that takes a callback, and it is evaluated whenever Judo is rendering an Experience.  You return a dictionary of the desired key-value pairs.

```swift
Judo.sharedInstance.userInfo = {
    [
        "userID": "80000516109",
        "firstName": "John",
        "avatar": "https://reqres.in/img/faces/1-image.jpg",
        "pointsBalance": "54,231",
        "subscription": "Premium",
        "memberSince": "2020-07-05T04:04:00Z"
    ]
}
```

## Usage within an Experience

The designer can then consume these values in several different ways using Judo's interpolation syntax, prefixed with `user.`. In a text field, they can use something like the following in a Text layer:

    Good morning, {{ user.name }}.

And a URL in an Image layer might be something like:

    http://myapi.example.com/v1/users/{{ user.id }}/avatar.jpg
