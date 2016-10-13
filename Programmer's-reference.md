*CPT* went through countless of changes, so the API looks how it looks. And be assured, this is the *nicer* version, our UI developers had to go through hell (all the time changing APIs, functions, parameters, ...).

There are two main channels when communicating with *CPT*: commands and notifications. Commands are located in class `com.croconaut.cpt.data.Communication` while notifications are handled via `com.croconaut.cpt.ui.CptReceiver` which you must inherit from and put this instance into `AndroidManifest.xml`. See [WiFON mini](https://github.com/croconaut/wifon-mini) as an example of implementation. And then there's `com.croconaut.cpt.ui.CptController` which handles various low-level *CPT* settings and the mode it operates in. Very inconsistent, yes.

Before looking at each function, let's summarise what *CPT* can do for you:
* reporting nearby peers (ID + name)
* sending messages with a `Serializable` payload (text for instance) to specific recipient and getting an ACK for successful delivery
* sending so called local messages which can contain one or more attachments to specific recipient and getting an ACK for successful delivery
* sending so called broadcast messages (these must be non-local for the time being) to everyone nearby with the possibility to update its content with newer version (think of a message with peer's profile information)
* handling peer's trust -- you can decide from which peers you want to download big files, which peers to ignore (block) etc
* handling data exchange based on connectivity conditions, i.e. not to send big files to the application server if you're only on a mobile data plan
* using our *CPT Server* (the application server) as a middle man to deliver messages into other cities/countries where P2P doesn't stand a chance (and to invite your friends to use your app!)
