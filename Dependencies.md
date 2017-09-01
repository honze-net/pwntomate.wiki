# Dependencies
* Python 2.7.12+. Older versions might work, but are not tested.
* python-libnmap (It supports Python 2.6 up to 3.4)
* Tools like ssh-audit, sslyze, dirb, nikto are recommended, but not needed. You can use nearly any tool.

# Installation on Kali Linux 2016.2+
Python 2.7.12+ is already preinstalled on Kali.  
You will need python-libnmap, which is not installed by default:  
`pip install python-libnmap`

Now it is time to install pwntomate:  
`git clone https://www.github.com/honze-net/pwntomate`  
`cd pwntomate/`  
`chmod +x pwntomate.py # if not already executable`  
`./pwntomate.py`  
