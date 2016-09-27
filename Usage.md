Usage: pwntomate [options]

Options:  
`   -h, --help`  
`   --scan TARGETS`  
`   --scanxml NMAPXMLOUTPUTFILE`  
`   --output LOCATION`  
`   --tools LISTOFTOOLS`  

Examples:  
`pwntomate --scan targets.txt --output ./results/ --tools ssh-audit,sslyze,dirb,nikto`
`pwntomate --scanxml nmap.xml --output ./results/ --tools all`