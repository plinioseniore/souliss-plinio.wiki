# Getting Started with Souliss #

Souliss is a framework that runs with different configurations over more hardware platforms, so a bit of configuration is requested before compiling, the following checklist should help you in the first approach with Souliss. Take your time to read basic documentation, as this will help you saving time to build your first running project.

## Getting Started Checklist :

* Get the last supported Arduino IDE
* Verify the hardware platform
* Get the last Souliss code for Arduino / AVR
* Get the last Souliss Android application
* Verify the Blink exampele
* Configure the Souliss
* Compile and load Souliss, then have fan

## Step 1 : Get the last supported Arduino IDE ##

Souliss is written mostly in C, with some C++ and can be easily ported on every microcontroller, although is released to be compiled directly with the Arduino IDE.

In release notes we specify which is the latest supported Arduino IDE, actually the code is tested on Arduino IDE 1.5.4 release2 and that one is considered the supported one.

You may use different release, but consider that support through the [Community] is offered only for that IDE release.

## Step 2 : Verify the hardware platform ##

Souliss includes low level drivers for the interaction with hardware transiever and I/O boards, so it can run natively over selected platform. The wiki contains a list of the [SupportedHardwarePlatform  supported hardware] that you can use out of the box.

All Arduino-compatible boards can potentially run Souliss, but not all platforms can run the full set of functionalities, as Souliss is written to *fit in ATmega328P and have a RAM footprint as low as 2 KBytes*.

If you are planning to use an Arduino compatible board that is not listed above, you should care to use a board with a supported media controller like *ENC28J60, W5100 or AT86RF230*. These can be mixed in bridges to get wired or wireless connectivity forming a distributed home automation network.

## Step 3 : Get the last Souliss code for Arduino / AVR ##

From this website you can [get](Downloads) the last code as compressed file, use WinRar or 7Zip to extract libraries and move them into the Arduino IDE "libraries" folder. If the IDE is already open, close and open again, 
you have to see under _File -> Example->Souliss_ a list of examples.

## Step 4 : Get the last Souliss Android application ##

There are multiple user interface that can be used with Souliss, the offial [Android](SoulissApp) application is the most suitable one to start.

You can download the Souliss Android application from the [Google Play Store](https://play.google.com/store/apps/details?id=it.angelic.soulissclient) and install it on your device.

Basic configuration only requires a local Souliss address, start with your local LAN network and plan more complex and secure configurations (port-forwarding, VPNs). [AndroidApplication App] background service keeps the app synchronized with Souliss network; by default it is disabled but we suggest to enable it in order to take advantage of every feature.

## Step 5 : Verify the Blink example ##

If is the first time that you use your Arduino board, the best is start with a simple example, to be sure that your IDE is ready for compiling. From the menu File -> Examples -> Basics you load the Blink sketch.

From the Arduino website (http://www.arduino.cc/) you can get the starting guide for the Blink example. Once you will compile and run Blink properly, you can move to next step.

## Step 6: Configure Souliss features ##

You need to specify which is your hardware platform, follow the [Quick Configuration](Quick Configuration) guide to setup properly Souliss before compile. Then ensure to have a proper configuration of you network on the IP side.

## Step 7 : Compile and load Souliss, then have fun ##

Once configured as per example guideline, load the example [_Souliss_ex01_HelloWorld_eth1_](http://code.google.com/p/souliss/wiki/Souliss_ex01_HelloWorld) from the IDE in _File -> Examples -> Souliss_ then compile it.

Then start to play with the Android application, set the IP address of your Souliss board and interact with your Things.

Enjoy and use the forum if more support is requested.