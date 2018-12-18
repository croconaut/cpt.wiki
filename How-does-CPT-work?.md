One of the most commonly asked questions we had been facing during our "startup venture" was: how does it work? How come nobody else did it? It's some kind of secret, unpublished, forbidden, hidden programming magic?

In fact, the principle is quite simple, it had been considered even by our "competitors" but rejected for various reasons. Our first version from 2014 used randomly enabled/disabled hotspots -- i.e. it was pretty dumb and the latency of message delivering was directly related to it. The device had either enabled hotspot or was scanning for specially named hotspots around. After the failure to make a reliable (and low latency) messaging platform out of it we were pretty close to give everything up.

However, we had (on paper :)) an idea how to utilise a new technology coming with Android 4.0, *WiFi Direct*. This technology seemed like a perfect tool for our goal -- working parallel to normal WiFi connections, built into TVs and other consumer devices, customisable discovery protocol. However, it wasn't that easy -- if you wanted to connect two devices, you had to enter a PIN, i.e. answer an dialog. For every new device. This is unacceptable of course, so we had to think of other ways.

The final (and more or less working) version works like this:

1. each device does WiFi Direct `Service Discovery`, looking for compatible peers

1. in the same time, each device announces the vital information over the air using WiFi Direct `Service Info`

1. when two or more peers are nearby, using a deterministic algorithm, one device acts like a beacon (and creates a WiFi Direct `Group`) and the other device(s) is/are, still using `Service Discovery`, waiting for this group to appear

1. as soon as the group is found, the clients switch to the classic WiFi connection and exchange data with the server

This has several implications:

* if peer is connected to a local network, it can't connect to anyone else (fortunately, the handshake algorithm takes this into account, see below)

* if peer has created a group, it can't connect to any other peer (unfortunately; this would allow creating true mesh networks without any disconnections. It's caused by the way the route table is updated -- 192.168.49.x netmask, which is used by the p2p group, is placed as the first entry effectively making all connection attempts to other peers just a localhost connection) but still can be connected to a local network

* if two or more peers are connected to a local network, they can't connect to each other; there are three ways to work around this (*CPT* supports two of them in parallel but [it's not perfect](https://github.com/croconaut/cpt/issues/1)):
  * the peers still know about each other (via service discovery) so they know the IP addresses of each other
  * the peers can communicate via the Internet (more about this below)
  * the peers would communicate via broadcasts on the local network (it was part of *CPT* some time ago but it has proven to be very unreliable, esp. when using [Network Service Discovery](https://developer.android.com/training/connect-devices-wirelessly/nsd.html), a lot of strange crashes and device reboots (!))

We chose the "under no circumstances it is allowed to disconnect the user from the Internet" approach deliberately, to keep user experience (annoyance ;)) as good as possible.

And as for why nobody else did it -- it's not so easy to debug. It took literally *years* to uncover every nuance in the Android WiFi framework and even today I can't say I understand everything. The main reason is that the whole framework is very fragile -- you can't deliberately mixing service discoveries, groups, connections ... all operations must be precisely aligned. So if *CPT* is worth anything, it's because of this know-how.