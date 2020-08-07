# Install CARPA
***
### Install/Update Packages
* Install packages
```
apt-get install -y python-pip git tcpdump
```
## Download CIRCO latest release
```
git clone https://github.com/ekiojp/circo
```
## Install Python3 Requirements
```
cd circo
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```
## Configure CARPA
### Filter packets on public interface to avoid RST & ICMP packets out, block ping response
```
iptables -A INPUT -i eth0 -p icmp -j DROP
iptables -A OUTPUT -o eth0 -p tcp --tcp-flags RST RST -j DROP
iptables -A OUTPUT -o eth0 -p icmp --icmp-type port-unreachable -j DROP
```
### Update CARPA #Config section
```
vi carpa.py
```
Look for section below `# Config`

* Change AES `PHRASE` and `SALT`, these need to match `circo.py` config
```
PHRASE = 'Waaaaa! awesome :)'
SALT = 'salgruesa'
```
* Define `domain/sub-domain` (NS Server IP must be CARPA Public IP) and SEED/MAGIC to match `circo.py`
```
CONF = {'DEBUG': False,
        'CCNAME': 'evil.sub.domain',
        'MAGIC': 666,
        'SEED1': 1000,
        'SEED2': 5000,
        'SEED3': 8000
       }
```
* [Faraday](https://github.com/infobyte/faraday) integration settings for API access
```
FCONF = {'FSERVER': 'http://127.0.0.1:5985',
         'FWS': 'demo',
         'FUSER': 'faraday',
         'FPASSWD': 'changeme'
        }
```
