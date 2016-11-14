Usage: pwntomate.py [options]  

Options:  
` -h, --help`  
 `--scan TARGETS (not implemented)`  
 `--scanxml PATH (nmap xml file)`  
 `--output PATH (path prefix for all outputs. scheme: output/ip/port/tool)`  
 `--tools LISTOFTOOLS (not implemented)`  


Examples:  
`pwntomate.py --scanxml nmap.xml --output results`


You can do nasty things, but be careful:  
`pwntomate.py -i nmap.xml | sed '/#!\/bin\/bash/,$!d' | bash`
