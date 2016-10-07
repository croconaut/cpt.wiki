*CPT* has been built around three distinctive layers:
* link layer (handling wifi connections, discovery, establishing *connectivity*)
* network layer (socket communication, exchange of data, connection to the application server via the Internet)
* data layer (storage of the data, determining which data to exchange, communication with the client app which uses *CPT*)

*Link layer* is needed only for P2P communication. If you choose to use only Internet communication (i.e. messages coming from/to the application server only), link layer is disabled. Link layer is also responsible for most of the battery drain because service discovery is very battery hungry.

*Network layer* is just a wrapper for socket communication. We work with IP addresses, streams, nothing fancy. It's worth noting that to increase the user comfort/experience, *CPT* doesn't depend solely on P2P connection. If not disabled, any app using *CPT* may use our free-to-use *CPT Server* (a.k.a. the application server) as a middle man. So you can exchange data with one device, then another, this one connect to the Internet and transfer your messages to another city where it can be again distributed on P2P basis.