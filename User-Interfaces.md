# Introduction #

The User Interface is generally the set of tools used to interact with the nodes of the network, an User Interface could be a simple wall switch to power a device remotely or a complex software. 

# User Interfaces for Souliss #

## SoulissApp, Android User Interface ##

The first and official User Interface for Android is [SoulissApp](SoulissApp), this is an application able to connect to your network using the MaCaco protocol. It gets data using an Ethernet node as gateway to all others in the network.

SoulissApp follow a configuration-less approach, it detects automatically the [gateway node](QuickConfiguration) and is able to identify all nodes on your network, including the action that they can perform.

| ![](https://lh4.googleusercontent.com/-PSEZxGoDcgg/UVDGh5vA05I/AAAAAAAAAN0/MqxCSGceIJc/w283-h471-no/Screenshot_2013-03-25-22-45-15.png) | ![](https://lh4.googleusercontent.com/-nQo-SRuYFOw/Ue3IhgWw33I/AAAAAAAAAVs/kyFEE0RjT48/w283-h471-no/Screenshot_2013-07-08-01-52-41.png) | ![](https://lh4.googleusercontent.com/-vrlbcY4uiCU/Ue3IiPGGvyI/AAAAAAAAAV4/YDXT9b_bC5c/w283-h471-no/Screenshot_2013-07-23-01-53-19.png) |
| Sensors Graphs | Auto-configuration of the client | use Scene to group custom commands |

SoulissApp allow time and geo-referenced actions, so that you can control your devices based on the information collected by your smartphone.

Last, but extremely important, SoulissApp use !MaCaco, and event-based protocol. The time required to notify an event over your network and also event into your smartphone is impressive low.

## openHAB as User Interface ##

An increasing interest is around ![openHAB](http://www.openhab.org/) and it can be used as interface to Souliss using the [openHAB_native openHAB Binding for Souliss].

openHAB is a server written in Java that runs on mostly of the operative system and even on tiny nodes like Beagle Boards and RaspberryPi, it can work with multiple binding at same time allowing a centralized control.

| [https://lh6.googleusercontent.com/-a_RS7nTsQd0/Ux-QW07DV4I/AAAAAAAAA7E/GOzzZfQ9NRI/w380-h273-no/Schermata+2014-03-11+alle+20.52.54.png] | [https://lh6.googleusercontent.com/-mJtnG-mNy6w/Ux-QW25p75I/AAAAAAAAA68/15fjY7YkIdI/w380-h273-no/Schermata+2014-03-11+alle+20.53.22.png] | [https://lh3.googleusercontent.com/-FmX6jQgTwf4/Ux-QXCYvufI/AAAAAAAAA7I/7S14NQRsvA4/w380-h273-no/Schermata+2014-03-11+alle+20.53.57.png] |
| Main web view | Node 0 | Node 1 |

Using Souliss you can build a network of Arduino nodes that interact with openHAB and use its functionality. The openHAB interation isn't configuration-less and require a more detailed knowledge of the two systems (Souliss and openHAB) but it opens to a thousand of possibility, including the remote control via web browser and the integration with commercial products.