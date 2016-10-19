There's so much to do and improve but so little time (and energy, after all those years...). If we manage to make the technology useful, we could work on some of the following.

High level ideas (more architecture oriented):
* Multi-application support (so more than one app per device can be linked with *CPT*)
* Encryption and authentication (using [Off-the-Record Messaging](https://en.wikipedia.org/wiki/Off-the-Record_Messaging) and [Socialist millionaire Problem](https://en.wikipedia.org/wiki/Socialist_millionaires) ... nearly done!), SSL/HTTPS for communication with the application server
* Persistent connections -- so one device could stream audio/video to others (this is actually very trivial to implement...)
* Transition to [Firebase](https://firebase.google.com/) and scrap off the whole SQLite nonsense
* Research into Bluetooth LE, rooted devices, ...

Low level ideas (more technology oriented):
* Don't do `Service Discovery` when connected to the Internet, just enable the group, as an answer to [#1](/croconaut/cpt/issues/1). This is not such a huge challenge to make it work (other peers see they must connect to this device or use the application server if they are connected to local network as well) but there's one problem -- if the device which has created group has a local message (file) for someone who is nearby but not connected to local network. Right now we allow broadcasting only one target ID in `Service Info` so if there are two local messages for different peers, we don't know which one to prioritise. This requires either much more flexible `Service Info`s or some kind of multiplexing, i.e. changing the target ID every 10 seconds or so.
* Don't rely on device's local time. Right now, it takes very little to let *CPT* do terrible things like deleting messages and reconnecting -- one device can set its time one month in the future and we're screwed (device will keep connecting, exchanging data, deleting data, connecting, ...)
* Don't use Java's serialisation when sending objects via network, use something more like [Gson](https://github.com/google/gson). Same goes for storing objects in the database, now it's just hardcoded SQL statements.
* Regulate the amount of used storage, take battery/memory state into account, ...
