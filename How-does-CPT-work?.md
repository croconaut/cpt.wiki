One of the most commonly asked questions we had been facing during our "startup venture" was: how does it work? How come nobody else did it? It's some kind of secret, unpublished, forbidden, hidden programming magic?

In fact, the principle is quite simple, it had been considered even by our "competitors" but rejected for various reasons. Our first version from 2014 used randomly enabled/disabled hotspots -- i.e. it was pretty dumb and the latency of message delivering was directly related to it. The device had either enabled hotspot or was scanning for specially named hotspots around. After the failure to make a reliable (and low latency) messaging platform out of it we very pretty close to give everything up.

However, we had (on paper :)) an idea how to utilise a new technology coming with Android 4.0, *WiFi Direct*. This technology seemed like a perfect tool for our goal -- working parallel to normal WiFi connections, built into TVs and other consumer devices, customisable discovery protocol. However, it wasn't that easy -- if you wanted to connect two devices, you had to enter a PIN, i.e. answer an dialog. For every new device. This is unacceptable of course, so we had to think of other ways.

The final (and more or less working) version works like this:
1. each device does WiFi Direct `Service Discovery`, looking for compatible peers
1. in the same time, each device announces the vital information over the air using WiFi Direct `Service Info`
1. when two or more peers are nearby, using a deterministic algorithm, one device acts like a beacon (and creates a WiFi Direct `Group`) and the other device(s) is/are, still using `Service Discovery`, waiting for this group to appear
1. as soon as the group is found, the clients switch to the classic WiFi connection and exchange data with the server