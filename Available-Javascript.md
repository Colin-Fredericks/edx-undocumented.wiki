This is a (probably incomplete) list of the javascript frameworks available to people creating front-end javascript designed to run within edX.

* Underscore, version at least 1.8.3
* JQuery, version at least 2.2.4
* JQuery UI at least 1.10.0
* Logger, which allows you to send JS objects directly to the edX logs via `Logger.log()`.
* An `analytics` object, including such things as `analytics._user._getTraits()` that has the user's e-mail and username.

When the new UI hits, all of this will be held inside the content iframe, and none of it will likely be available from the top-level page. Luckily any JS you include via tags will be inside that iframe; you just need to remember to move into the iframe if you're testing things out in the browser console.

