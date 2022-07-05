### Features of the trainer
The trainer can be controlled through a web application on the ESP32, you can use a phone or a PC to connect to it. The menu provides the following features:
 - Adjust the power measurement
 - Check the current connectivity and measured values
 - Perform a spindown, similar to pushing the spindown button
 - Save the spindown result or reset it to the default value
 - Set the trainer resistance manually when not connected to Zwift
 - Set the watts to ride in erg mode when not connected to Zwift

### Connect to your ESP32 device
The ESP32 will work as a wifi access point and as a wifi device at the same time.
Both modes provide all the features, however when using the access point mode you always have to connect your laptop or phone to the ESP32's wifi. If your ESP32 is connected to your home network, you can remain connected to your home network and still access all features of your trainer.

To connect initially you have to use the access point mode. Start your ESP32 and connect your laptop or phone to the ESP32's wifi:

<kbd>
<img width="293" alt="IMG_2891" src="https://user-images.githubusercontent.com/73771885/177341557-0b5c1686-4465-4569-ac97-f819bab71210.PNG" border="1">
</kbd>

Next, enter the IP Address 192.168.4.1, you'll see this screen:

<kbd>
<img width="293" alt="IMG_2888" src="https://user-images.githubusercontent.com/73771885/177341949-7ddcdcad-9a9b-4c22-8e78-2c7a413ea2b3.PNG" border="1">
</kbd>

Being directly connected to the ESP32 access point, you can already use all the features. However it will be more comfortable if your ESP32 is connected to your home wifi. To do this, navigate to tab "Connect WIFI" and enter Wifi name an password and save the credentials:

<kbd>
<img width="293" alt="IMG_2887" src="https://user-images.githubusercontent.com/73771885/177342672-0048bea7-2aaf-473c-b7c9-2ca4afb64823.PNG" border="1">
</kbd>

Now your ESP32 will reboot and you will temporarily lose the connection. After a few seconds, connect once again to the ESP32 access point and navigate to "Connect WIFI". If the credentials of your home wifi are correct and the ESP32 was in range of the wifi, it should be connected and display an IP address. This is the IP address of your ESP32 in your home wifi.

<kbd>
<img width="293" alt="IMG_2894" src="https://user-images.githubusercontent.com/73771885/177343000-73d2275f-52c7-4d8c-ade3-8de1b768adf5.PNG" border="1">
</kbd>

Now connect your phone or laptop to your home wifi and click on this IP address - your ESP32 is now accessible through this IP address. The IP address typically doesn't change, you can bookmark it.

<kbd>
<img width="293" alt="IMG_2896" src="https://user-images.githubusercontent.com/73771885/177343464-1d336650-592c-461a-bb93-d572c736d14c.PNG" border="1">
</kbd>






