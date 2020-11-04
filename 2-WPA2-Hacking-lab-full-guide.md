## Setup

Open the command line and load the module mac80211_hwsim

`modprobe mac80211_hwsim radios=4`

The option radios=4 will setup 4 virtual wifi cards, check them by typing :

`ifconfig`

You should see wlan0, wlan1, wlan2 and wlan3 ready to use.

[![Screenshot-2020-11-04-14-30-18.png](https://i.postimg.cc/QtzzhFdm/Screenshot-2020-11-04-14-30-18.png)](https://postimg.cc/ftxCvTXS)

## Passive Attack

Check solution in Docker Security Playground.

## Active Attack

Start the lab Crack_WPA2-CCMP in Docker Security Playground. 

Once started you will see the AP NetworkSecurity-DSP, but you will not be able to perform a deauth attack on the station because that simulation runs with tcp-replay, let's ignore it and setup a hostapd AP instead.

continuare








