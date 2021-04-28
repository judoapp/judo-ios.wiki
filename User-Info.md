# User Info

Your app can expose custom information that is then made available in Experiences.  It can be used for doing user-specific personalization, interpolating them into both text copy and even into URLs, for Actions (buttons), Images, Web Views, Media Views, and even Data Sources, enabling many personalized integrations with other systems.

## Usage

On the `Judo.sharedInstance` singleton, there is a settable property that takes a callback, and it is evaluated whenever Judo is rendering an Experience.  You return a dictionary of the desired key-value pairs.


    /// Set this closure value to a function that will return a dictionary of strings, that correspond to the way User Info is configured in your Experiences. These will be interpolated into your Experiences.
    ///
    /// Eg. `userID`, `rewardsProgramPoints`, etc.


## Usage within an Experience

The designer can then consume these values in several different ways using Judo's interpolation syntax, prefixed with `user.`. In a text field, they can use something like the following in a Text layer:

    Good morning, {{ user.name }}.

And a URL in an Image layer:

    http://myapi.example.com/v1/users/{{user.id}}/avatar.jpg
