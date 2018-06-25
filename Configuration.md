----
**Configuration contents**
* [Search](#search)
* [Setting](#setting)
* [Firmware Upload](#firmware-upload)
----


## Search
First, you could search devices use '-s' or '--search' option. 

    $ python wizconfig.py -s

And then **mac_list.txt** is created, there is MAC address information of each device.

mac_list.txt file will be used when multi-device configuration. (-a or -m or other options)

----

## Setting

First, find the option(s) for you want to set from [Options](https://github.com/Wiznet/WIZnet-S2E-Tool/wiki/Options). 

And then config the device(s) use following command.

* Single Device

      $ python wizconfig.py -d 00:08:DC:XX:XX:XX [Options ...]
    
* All Devices

      $ python wizconfig.py -a [Options ...]

----

## Firmware Upload

### Step 1 - Set IP address
When do device's firmware upload, need TCP connection with the device to send Firmware file.

So first, use **-m/--multiset** option for **set IP address to the same network-band as host**.

    $ python wizconfig.py -m <IP address>

### Step 2 - Firmware upload
Next, prepare the firmware file. You must use **App Boot firmware** file when doing this. 

To download firmware file, refer below link.
- https://github.com/Wiznet/WIZ750SR/releases
- https://github.com/Wiznet/WIZ750SR/tree/master/Projects/S2E_App/bin

If the file is ready, perform the F/W update with the following command:

* Single device

      $ python wizconfig.py -d 00:08:DC:XX:XX:XX -u <F/W file path>

* All device

      $ python wizconfig.py -a -u <F/W file path>

**Upload Example**

Confirm your host's network band and set IP address for multiple devices.  \
And need to perform -s/--search option before this because -m/--multiset command use 'mac_list.txt'.\
If your host PC use IP '192.168.0.X',

    $ python wizconfig.py -s
    $ python wizconfig.py -m 192.168.0.100

   This is just example. You can any address that not use, instead of '100'.

   Single device F/W upload (if mac address is '00:08:DC:AA:BB:CC')

    $ python wizconfig.py -d 00:08:DC:AA:BB:CC -u W7500x_S2E_App.bin

   All device F/W upload (in mac_list.txt)

    $ python wizconfig.py -a -u W7500x_S2E_App.bin 

----


