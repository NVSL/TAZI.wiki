You can connect to the RPi loaded with TAZI over USB-Ethernet. This feature has currently only been tested with Ubuntu.

Plug the RPi into a power source and connect the RPi to your machine.
This should register the RPi as an Ethernet device. Now, we need to configure the RPi to act as a shared connection. 

First, find the connection corresponding to the RPi:

![how_to_1](https://raw.githubusercontent.com/NVSL/TAZI/master/wiki_imgs/how_to_connect_to_rpi.png)

Then, set the IPv4 connection method to "Shared to other computers"

![how_to_2](https://raw.githubusercontent.com/NVSL/TAZI/master/wiki_imgs/how_to_connect_to_rpi_2.png)

Now you should be able to connect to the pi!

You can ssh into the pi:

    ssh pi@10.42.0.100

You also can access the TAZI Control Panel at: [http://10.42.0.100:8080/](http://10.42.0.100:8080/)