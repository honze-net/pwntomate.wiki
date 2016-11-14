Usage: ./pwntomate.py [options]  

Options:  
` -h, --help`  
` -i, --inputxml PATH (nmap xml file)`  
` -b, --baseoutputdir PATH (path prefix for all outputs. scheme: baseoutputdir/ip/port/toolname)`  

Examples:  
`./pwntomate.py --scanxml nmap.xml --output results`

You can do nasty things, but be careful:  
`./pwntomate.py -i nmap.xml | sed '/#!\/bin\/bash/,$!d' | bash`
