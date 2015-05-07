# Introduction

This is an example configuration that match the example [e01_HelloWorld](https://github.com/souliss/souliss/blob/friariello/examples/ethernet/e01_HelloWorld/e01_HelloWorld.ino) with a single Ethernet node, is a good starting point to use [openHAB](openHAB Binding) with a Souliss network.

## Binding Configuration

Edit your Edit .\openhab\configurations\openhab.cfg file as follow, use the IP address that you have configured in your Souliss board. If you are using the example [e01_HelloWorld](https://github.com/souliss/souliss/blob/friariello/examples/ethernet/e01_HelloWorld/e01_HelloWorld.ino) the IP address is obtained through your router DHCP and is not defined in the example sketch itself.

In this case, using [SoulissApp](SoulissApp) you can quickly see the IP address of your board in the main menu, because the Android application is able to retrieve the address automatically directly from the board.

```java
#######################################################################################
#####                        Binding configurations                               #####
#######################################################################################


################################ Souliss Binding ##########################################
#
# Souliss TEST 
# 
# For ITEM defination in file .item 
#{souliss=<Typical>:<nodeID>:<slot>:[<bit>]}

souliss:IP_LAN=192.168.1.XXX
souliss:USER_INDEX=72
souliss:NODE_INDEX=133
#SERVERPORT - Leave empty for casual port
souliss:SERVERPORT=

#time in mills
souliss:REFRESH_DBSTRUCT_TIME=600000
souliss:REFRESH_SUBSCRIPTION_TIME=120000
souliss:REFRESH_HEALTY_TIME=60000
souliss:REFRESH_MONITOR_TIME=500
souliss:SEND_DELAY=1500
souliss:SEND_MIN_DELAY=100
souliss:SECURE_SEND_TIMEOUT_TO_REQUEUE=5000
souliss:SECURE_SEND_TIMEOUT_TO_REMOVE_PACKET=30000
```

## Sitemap

Define your sitemap as follow, this will build a ligh siwtch a two items with health and last data access.

```java
sitemap default label="Main Menu"
{
Frame label="Souliss - Hello World" {
		Switch item=SimpleLight mappings=[ON="ON", OFF="OFF"]
		Text item=HEALTHNodo0 icon="icon16x16"
		Text item=TIMESTAMP_Nodo0 icon="icon16x16"
	}		
}
```

## Items

The *Items* match the [Typicals](Typicals), in this configuration file you are simply matching the type of logic (that is the Typical itself) and the location as node and slot.

```java
Group All
Group grp1              (All)
Group Diagnostic        (All)
Group TechnicView_Node0 (All)

Switch SimpleLight 	"SimpleLight" (grp1, TechnicView_Node0) {souliss="T11:0:0", autoupdate="false"}

Number HEALTHNodo0 "Health Node 0 [%1d]" <keyring> (Diagnostic, TechnicView_Node0, Health) {souliss="D98:0:998"}
String TIMESTAMP_Nodo0 "Update Node 0 [%1$td.%1$tm.%1$tY %1$tk:%1$tM:%1$tS]" <keyring> (Diagnostic, TechnicView_Node0) {souliss="D99:0:999"}
```

## The Result

If you have configured correctly Souliss and openHAB, you can see and control the switch from the openHAB interface
![](https://github.com/souliss/wiki-images/blob/master/examples/openHAB_example.png?raw=true)