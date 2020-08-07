# Demo v1

[Demo Video](https://vimeo.com/299122405)

Hostname `jaula` is a Raspberry Pi Zero with Adafruit 2.8" TFT and Buffalo WLI-UC-GNM
dongle (also connect an USB LAN adaptor for mgmt), will be running `jaula_v1.py`

Hostname `carpa` is a Raspberry Pi 3 running DHCP, eth0 connected to Cisco 2960-8TC and
console to the switch, we also run `carpa_v1.py` (this can be on Internet)
From here we can connecto our fake Cisco 3845 switch (circo_v1.py) like an automation system
The onboard wlan0 is used for mgmt

Hostname `circo` is **the** Raspberry Pi Zero W running `circo_v1.py`
We use a Buffalo WLI-UC-GNM dongle for Wireless exfiltration (wlan1) and onboard for
mgt (wlan0). USB LAN adapter (eth0) connected to the Cisco switch.
The PoE & DC-DC are used to provide power (5V) to the Raspberry

**Demo Enclosure Only**

![box](https://circo.cc/img/demo.jpg)
