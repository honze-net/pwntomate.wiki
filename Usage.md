Usage: ./pwntomate.py [options]  

Options:  
` -h, --help`  
` -i, --inputxml PATH (nmap xml file)`  
` -b, --baseoutputdir PATH (path prefix for all outputs. scheme: baseoutputdir/ip/port/toolname)`  

Examples:  
`./pwntomate.py -i nmap.xml` outputs some information and a shell script to stdio.

You can do nasty things, but be careful:  
`./pwntomate.py -i nmap.xml | sed '/#!\/bin\/bash/,$!d' | bash` pipes the shell script directly to bash.
