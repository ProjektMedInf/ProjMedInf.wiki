# Link summary for WiFi card hacks

* [Eye-Fi hack](https://www.os3.nl/_media/2013-2014/courses/ot/connor_stavros.pdf)
* [PQI AIRCard firmware hack Part3](https://lemoidului.wordpress.com/2013/03/06/linux-is-everywhere_pqi-aircard-partie-iii-les-mains-sous-le-capot/)
* [Transcend hack (very detailed)](https://haxit.blogspot.co.at/2013/08/hacking-transcend-wifi-sd-cards.html)
* [CriptoCamera](https://we.riseup.net/avana/criptocamera)
* [WIFI SD list](https://wikidevi.com/wiki/List_of_Wi-Fi_Flash_SD_Cards)

# Downloads
* [PQI Firmware](http://www.pqigroup.com/driver_download.aspx?mnuid=1415&modid=166&driverId=249)

# PQIAirCard Hacking

Inserting the card in a notebook does not make the wifi network hosted by the card show up. The only way to get around this for now is to insert the card into the DSLR. This makes the wifi show up. Connecting to the network is possible without any password. A telnet session can be started with:
    
    telnet 192.168.1.1
    
Updating the card's firmware is possible with downloading the firmware from the above mentioned link.

First we tested installing the firmware provided by Dmitry Grinberg provided [here](http://dmitry.gr/index.php?r=05.Projects&proj=15.%20Transcend%20WiFiSD). After placing the 4 files:
 * image3
 * initramfs3.gz
 * mtd_jffs2.bin
 * program.bin

in the root folder of the mirco sd memory card, we inserted the wifi sd card in the camera and powered it on. Now we are able to discover a new network called WIFISDV1.6, which indicates that the update process is ongoing.