**CPT** stands for "Croconaut Public Transport". It's a P2P framework / stack / library we started developing in March 2014 under the label [Croconaut](https://www.facebook.com/croconaut), as our attempt to make a startup out of it.

The startup idea was based on very naive assumptions like "if we think really hard how to do it, then we will just hand it to an Android developer and he will implement it for us in three months" or that we actually don't need to know anything about the target platform (despite the fact we all had an IT background...).

Another important fail was that we didn't realise there's plenty of [[other competing p2p stacks|Other-P2P-stacks]] with much better commercial and financial coverage than us. So around August 2014 it became clear we are really in no position to expect any fast success nor our money back and we switched into a "working during evenings, after our jobs which actually pay the bills" mode.

However, while observing one failure after another, I ([Miro Kropacek](https://github.com/mikrosk)) did learn something, too. I'd jumped on the Android train, learnt all I could about Android and P2P networks and picked up the torch. For two consecutive years we have been making our way on two separate fronts -- one is *CPT* and the other one is [WiFON](https://github.com/croconaut/wifon).

*WiFON* has been been built on the ruins of the *Croconaut Messenger* and another app we planned to release afterwards, *Rate Me, Buddy!*. The idea was to collect likes for profiles / statuses and compete with other users, typically at school.

*CPT* went through countless changes and rewrites, sometimes because the technology wasn't up to it, sometimes because I found some critical obstacle and/or bug in Android and sometimes because the source code had become such incredible mess that I couldn't read it anymore.

Initially, *CPT* was planned as a standalone app which will be used by other P2P-enabled apps as a kind of coordinator ("postman") but this brought many problems, mainly with security and sharing. Also, from user experience perspective, we verified it's very hard to convince the average mobile phone user to download *another* app (because it looked like a scam attempt). So in the end, *CPT* is a library. Currently it doesn't support multi-app usage (yet) but it's doable (in much better way as with a separate app).

Right now, *CPT* is closed source, free to use for any non-commercial project. See [WiFON-mini](https://github.com/croconaut/wifon-mini) as an example of use. It's not impossible that we will release it as open source, to make it possible to merge with apps like [Signal](https://whispersystems.org/) or help out with similarly aimed projects.