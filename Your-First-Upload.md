# Introduction #

In order to simply the first upload of the [Souliss](http://www.souliss.net) sketches into your Arduino or compatible board, we have build a step by step guide with relevant screenshots. Is based on Windows, but is similar for people that use Arduino IDE under Linux.

## Prerequisites ##

You are yet an Arduino user and you are able to load the Blink example

## Lets start ##

At time of this guide the Arduino IDE supported in Souliss is the 1.5.4 and the last Souliss release is the Alpha 6.1.4, use the latest [available](Download) at your time.

In this guide it will be shown how to load the Souliss' [HelloWorld](Souliss_ex01_HelloWorld) sketch, is not shown here how to configure the [SoulissApp](SoulissApp) Android application.

### Get the latest Souliss code ###

You can get the last Souliss code from the [Google Code Repository](Downloads), access it from the previous link or from the [Souliss website](http://www.souliss.net)

![](https://lh5.googleusercontent.com/-662K5jg1dTo/UhjHreHH1JI/AAAAAAAAAhw/jzPhB0a6nmM/s640/001%2520-%2520Souliss%2520Website.png)

Go into the [Downloads](Downloads) page and select the repository link from Google Drive.

![](https://lh3.googleusercontent.com/-zRWDIvSIbGM/UhjHrQyp5FI/AAAAAAAAAho/1JP-01yW6nA/s800/002%2520-%2520Souliss%2520Code%2520Repository.png)

Download the last available code, you will get a ZIP file that contains documents and code.

![](https://lh4.googleusercontent.com/-CL0aHyscU1A/UhjHrcCuH7I/AAAAAAAAAh0/2A42Vmhet4E/s800/003%2520-%2520Souliss%2520code%2520and%2520docs.png)

The /docs folder contains some PDF documents, are not for beginners so skip directly to the /souliss folder and copy and paste it into the /libraries folder of your Arduino IDE.

![](https://lh5.googleusercontent.com/-N4M29oY8xKI/UhjHr8WJ9tI/AAAAAAAAAh8/Ks-0kvxp4Pc/s800/004%2520-%2520Copy%2520and%2520paste%2520Souliss%2520in%2520the%2520Arduino%2520IDE.png)

Is suggested to avoid the use of the Arduino IDE into the Program Files folder, use the Desktop instead. Once loaded the /souliss folder into the /libraries folder of the IDE, you can start the IDE from the arduino.exe file

![](https://lh6.googleusercontent.com/-NtbuJdOv76I/UhjHsJn9y-I/AAAAAAAAAjE/noqqIiwZPYQ/s800/005%2520-%2520Load%2520Hello%2520World%2520Example.png)

Now the in File->Example there is the souliss submenu that contains all the example, start with the Hello World one on the top of the list.

![](https://lh4.googleusercontent.com/-Zu7ktXnawQ0/UhjHsCgrj8I/AAAAAAAAAiM/GH5KVBMdCwE/s800/006%2520-%2520Configuration%252C%2520step%25201.png)

Once opened at the top of the sketches there are some comments (in grey) that describe the purpose and give some information to be followed before compiling and load the code.

Basically, Souliss runs on several platforms and before compile shall be specified your one. Suppose to use Arduino Ethernet (that is listed in the supported for that sketch).

![](https://lh3.googleusercontent.com/-RUbk0VuL4cU/UhjHsT4R7EI/AAAAAAAAAiE/0BBitwOvTT0/s800/007%2520-%2520Configuration%252C%2520step%25202.png)

The highlithed row says that the configuration parametes are located into the [QuickCfg.h](QuickConfiguration) file, we can select 0x03, 0x04 and 0x05 that as seen before, correspond to the board that we are willing to use. Arduino Ethernet has code 0x03.

![](https://lh3.googleusercontent.com/-TZtfB1gJ5Yo/UhjHtL3uYuI/AAAAAAAAAiU/a1VPsRDYm7Q/s800/008%2520-%2520Open%2520the%2520QuickCfg%2520file.png)

We go back to the /libraries folder of the Arduino IDE and then into /souliss/conf, here there are all the configuration files available. For most of the standard use, only [QuickCfg.h](QuickConfiguration) is required. Open with [Notepad++](http://notepad-plus-plus.org/) to view properly the code, don't use the Windows Notepad.

![](https://lh5.googleusercontent.com/-nw9e9P-7D2E/UhjHtbCvdII/AAAAAAAAAic/GUC5aVudF_Q/s800/009%2520-%2520Edit%2520QuickCfg%252C%2520step%25201.png)

Scroll down up to the QC_BOARDTYPE and select the Arduino Ethernet 0x03 code, save the file and go back to the Arduino IDE (don't close Notepad++).

In the sketch is also requested to define some base IP configuration, that are available in the [QuickCfg.h](QuickConfiguration) file

![](https://lh3.googleusercontent.com/-BEgUDv1VnLw/UhjHtoOwy7I/AAAAAAAAAio/ghXI_wNuoyU/s800/010%2520-%2520Edit%2520QuickCfg%252C%2520step%25202.png)

A [QuickConfiguration detailed] description of how to configure the BASE IP ADDRESS is available in the wiki, but as thumb rule just get your PC local address and put the last values as zero.

![](https://lh4.googleusercontent.com/-rBwivqIhi7U/UhjHtzyEqQI/AAAAAAAAAis/0_a5n-4p7PA/s800/011%2520-%2520Check%2520for%2520your%2520IP%2520address.png)

The default configuration contained in QuickCfg.h is working for most of the home network.

![](https://lh5.googleusercontent.com/-LClqyVZUZJc/UhjHuE9EJEI/AAAAAAAAAiw/IyQMQwPh390/s800/012%2520-%2520You%2520Souliss%2520Board%2520Address.png)

Now you need to understand which is the IP address of your board, into the sketches is used as node address 0x0011 that in decimal is equal to 17, as rule the IP address of your board is the BASE IP ADDRESS where the last number is the node address. In this case BASE IP ADDRESS is 192.168.1.0 and the node address is 17, so 192.168.1.17 is your one.

![](https://lh5.googleusercontent.com/-bGLt2Tx4C-s/UhjHui4CjMI/AAAAAAAAAjI/BfMtMoeU-J8/s800/013%2520-%2520Sketch%2520Uploaded.png)

You should ensure that no other device has such IP address, if so, change the node address as 0x00nn where nn is a number that you like in hexadecimal.

Then save the QuickCfg.h file and load from the Arduino IDE your board.

![](https://lh4.googleusercontent.com/-QmG8O95oNCw/UhjHus1ZUsI/AAAAAAAAAjA/nXptxPJACR4/s800/014%2520-%2520Ping%2520your%2520board.png)

If all is ok, you can ping your board. You first Souliss node is online, just rember that IP address and move to the [SoulissApp](SoulissApp).