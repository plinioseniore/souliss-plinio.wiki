# Introduction #

ZozOt Open Energy Monitor is an Android application that pushes values from [SoulissApp](SoulissApp) (e.g. temperature sensors, humidity sensors, power sensors) on Emoncms Cloud Server (http://www.emoncms.org).


# Setup #

## Step 1 - Emoncms Setup ##

* Create an account on http://www.emoncms.org ;
* Log in with your account ;
* You can create needed inputs for your Souliss devices using the following URL on a browser: 

```C
 emoncms.org/input/post.json?node=0&json={INPUT_NAME:0}
```

 These are some example:

```C
 emoncms.org/input/post.json?node=0&json=temp_node0:0}
 emoncms.org/input/post.json?node=0&json={humidity_node0:0}
```

If the commands are correctly executed an *Ok* should appear on the windows browser;
* On the Emoncms "Input" tab the inputs created before should be visible (see the following screenshot);

![](https://lh4.googleusercontent.com/-K4RyrDeoeKA/U-io73UddVI/AAAAAAAABEw/KLcabMHKDNg/w747-h567-no/ZozOt_1.png)

* Create at least one feed for each input using the config tool (see Emoncms help for details);
* Create a dashboard with your preferred visualizations diagram, widgets and text (see Emoncms help for details);

![](https://lh3.googleusercontent.com/-C9c6GmG4bA8/U-io8CVRtrI/AAAAAAAABEs/E7QZEgZDd70/w747-h567-no/ZozOt_2.png)

## Step 2 - SoulissApp Setup ##

On SoulissApp is requested to enable the Zozzariello webserver from the following menu:

Option-> Background Services -> Zozzariello (Webserver) 

## Step 3 - ZozOt !OpenEnergyMonitor Setup ##

* [Download](Download) ZozOt OpenEnergyMonitor apk installation file for Android from [here](Download);
* Install .apk file on your Android tablet or smartphone (enable Unknown sources in your Android device);
* Start ZozOt OpenEnergyMonitor;
* Insert your Emoncms write Apikey (you can found it on "Account" tab of your Emoncms account) from:
 _Config -> Settings-> ApiKey_
* Eventually set an appropriate time interval for data and power sending time:
 _Config -> Settings-> Timing Data Push_
 _Config -> Settings -> Timing Power Retrieving_
* Read Souliss devices and Emoncms input:
 _Config -> Get nodes and stream_

* Bind Souliss Devices with Emoncms inputs:
 _Config -> Join Device to Streams_

For each Souliss devices, listed on the left, that you need to bind at an Emoncms input, select the relevant input that appear tapping the Windows at the right. Remember to enable that device tapping it (a blu line should appear under the device name).
At the end push the *Confirm* button at the bottom of the screen;

![](https://lh3.googleusercontent.com/-hW0DSyzZqaY/U-io8EH56QI/AAAAAAAABEg/I4-eeiNoyzs/w332-h567-no/ZozOt_3.png)
![](https://lh5.googleusercontent.com/-YlCc5GEVB9c/U-io9PAvGyI/AAAAAAAABE0/OE7RZoDXTtc/w332-h567-no/ZozOt_4.png)

* Push the **Disable** button, on ZozOt OpenEnergyMonitor main screen, for start sending data on Emoncms server.
  