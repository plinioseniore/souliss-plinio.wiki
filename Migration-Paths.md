# Introduction #

In some cases there isn't the opportunity to upgrade all nodes of a deployed installation to the last Souliss release available. The following guide provides details on compatibility between different releases.

## General Compatibility ##

The framework release are identified with a progressive number formed by at least two digits _mainrelease.subrelease_, an additional digit is added for minor release code as _mainrelease.subrelease.minorrelease_.

All code releases within the same subrelease are always assumed to be compatible with others in the same subrelease. As example 6.1.1 and 6.1.3 are compatible and you can have a running network with nodes having any 6.1.x release code running on it.

## Compatibility Table ##

The _General Compatibility_ rule is a constrained case and for some release is given the compatibility even over different subrelease or release.

The following table identifies the release that can be mixed with four levels:
* Full Compatibility (F),
* Full for Basic Networking Compatibility (FN),
* Partial Compatibility (P),
* No Compatibility (-).

You are allowed to run over your network different release between nodes if there is a _Full Compatibility_ or _Full for Basic Networking Compatibility_ statement. As with Basic Networking, all addresses and network path shall be defined manually.
Even in case of full compatibility, issues may be related to bugs resolved in later release.

A _Partial Compatibility_ means that your network will mostly continue to work while updating nodes, so you can even upgrade the nodes over a long time frame without losing (or with minor lacks) of functionality.

Migrating your nodes from a release that has _No Compatibility_ with the new one will result in a break of networking and features until all nodes will be upgraded.

/ | v7 | Alpha 6.1.x | Alpha 6.0.x | Alpha 5.2.x | Alpha 5.1.x | Alpha 4.0.x | Alpha 3.0.x
---| --- | --- | --- | --- | --- | --- | ---
v7 | F | FN | FN | P | P | - | -
Alpha 6.1.x | FN | F | FN | P | P | - | -
Alpha 6.0.x | FN |FN| F | P | P | - | -
Alpha 5.2.x | P |P | P | F | F | - | -
Alpha 5.1.x | P | P | P | F | F | - | -
Alpha 4.0.x | - | - | - | - | - | F | -
Alpha 3.0.x | - | - | - | - | - | -| F