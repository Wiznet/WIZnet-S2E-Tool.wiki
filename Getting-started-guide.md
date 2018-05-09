----
**Getting started guide contents**
* [Pre-Check](#pre-check)
* [Usage](#usage)
* [Search](#search)
----

## Pre-Check
### Python

WIZnet-S2E-Tool works on Python version 2.7 and 3.5, 3.6.
If you don't have Python, refer to https://www.python.org/

If python already installed, check the version as follow.

    $ python --version
    Python 2.7.X
or

    $ python --version
    Python 3.6.X
----

## Usage
    $ python wizconfig.py [Options ...]
You can see detail description as following command.

    $ python wizconfig.py -h

***<About Channel #N Options>***  

- 1 Port S2E devices
    - WIZ750SR Series
    - Use [Channel #1 Options](#channel-1-options) only.
- 2 Port S2E devices
    - WIZ752SR Series
    - Use [Channel #1 Options](#channel-1-options) & [Channel #2 Options](#channel-2-options) both.

And **all other options are common** for 1 port & 2 port S2E devices.

----

## Search
You could search devices use '-s' or '--search' option. 

    $ python wizconfig.py -s

**mac_list.txt** is created after search operation. This involves Mac address list.

----