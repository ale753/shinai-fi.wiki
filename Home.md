### Installation guide in Kali Linux

This is full tested on the last Kali Linux 2020 release https://www.kali.org/news/kali-linux-2020-2-release/

Open the command line and install docker :

`sudo apt install docker.io`

Install hostapd (it is needed at the moment, but in the future versions it will be accessible only with docker) :

`sudo apt-get install hostapd`

If you use Kali Linux you will have the module mac80211_hwsim needed to start the Wifi environments. This module unfortunately is not present in Docker on Windows and MAC machines, so you will need Kali Linux or another Linux distribution with mac80211_hwsim.

Clone the repository with

`git clone https://github.com/ale753/shinai-fi.git`
