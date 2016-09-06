that can be done in several ways (we won’t be able to cover all of them), including reviewing the API diff to stuff that looks weird


* Review tasks:

    * [ ] Review api definition & custom code for:
        * [ ] FIXMEs / TODOs
        * [ ] stuff that looks weird
        * [ ] long objc-looking names
        * [ ] obsolete
        * [ ] extraneous models
        * [ ] non-internal fields
        * [ ] async candidates
        * [ ] designated initializers
        * [ ] candidates for abstract types

    * [ ] Review api diff for:
        * [ ] stuff that looks weird
        * [ ] long objc-looking names
        * [ ] obsolete
        * [ ] extraneous models
        * [ ] non-internal fields
        * [ ] async candidates

https://gist.github.com/spouliot/ed4d466d733dfe1ee4b21b4317e370a1
https://gist.github.com/spouliot/fedea9ba7e1562acee5398baa47576de

might be worth looking into the API added in tvOS

* [x] ExternalAccessory (available, beta 6) [PR](https://github.com/xamarin/xamarin-macios/pull/751)
* [x] HomeKit (available, beta 6) [PR PENDING] [xcode8-homekit-review](https://github.com/rolfbjarne/xamarin-macios/tree/xcode8-homekit-review)
* [ ] MultipeerConnectivity (available, beta 6)
* [ ] Photos (available, beta 6)
* [ ] PhotosUI (available, beta 6)
    * [ ] Review api definition & custom code for:
        * [x] FIXMEs / TODOs
        * [ ] stuff that looks weird
        * [ ] long objc-looking names
        * [ ] obsolete
        * [ ] extraneous models
        * [ ] non-internal fields
        * [ ] async candidates
        * [ ] designated initializers
        * [ ] candidates for abstract types

    * [ ] Review api diff for:
        * [ ] stuff that looks weird
        * [ ] long objc-looking names
        * [ ] obsolete
        * [ ] extraneous models
        * [ ] non-internal fields
        * [ ] async candidates
* [ ] ReplayKit (available, beta 6)
    * [ ] Review api definition & custom code for:
        * [ ] stuff that looks weird
        * [ ] long objc-looking names
        * [x] obsolete
        * [x] extraneous models
        * [x] non-internal fields
        * [ ] async candidates
        * [ ] designated initializers
        * [ ] candidates for abstract types

    * Review api diff for:
        * [ ] stuff that looks weird
        * [ ] long objc-looking names
        * [ ] obsolete
        * [ ] extraneous models
        * [ ] non-internal fields
        * [ ] async candidates
* [x] UserNotification (available, beta 6) [PR PENDING] [xcode8-usernotification-review](https://github.com/rolfbjarne/xamarin-macios/tree/xcode8-usernotifications-review)
* [x] VideoSubscriberAccount (available, beta 6) [PR](https://github.com/xamarin/xamarin-macios/pull/752)