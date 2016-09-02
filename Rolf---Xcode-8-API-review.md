that can be done in several ways (we won’t be able to cover all of them), including reviewing the API diff to stuff that looks weird

[15:53]  
https://gist.github.com/spouliot/fedea9ba7e1562acee5398baa47576de

[
[15:56]  
might be worth looking into the API added in tvOS

[15:56]  
* ExternalAccessory (available, beta 6)
* HomeKit (available, beta 6)
* MultipeerConnectivity (available, beta 6)
* Photos (available, beta 6)
* PhotosUI (available, beta 6)
* ReplayKit (available, beta 6)
* UserNotification (available, beta 6)
* VideoSubscriberAccount (available, beta 6)

[15:57]  
^ and make sure we’re not bringing `[Obsolete]` API needlessly