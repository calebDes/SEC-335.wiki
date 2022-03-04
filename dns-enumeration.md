**DNS reverse lookup:**
* nslookup targetIp dnsServer

**NMAP commands used in the lab:**
* -Pn: disables host discovery ports only
* --open: specifies only open port/connections
* -p: selects ports
* -oG: grep output to file
* -sL: list targets
* --dns-servers: finds the DNS server of the host.

**grep/cut**
* grep -v removes specific inputs
* grep -E is used to find patters and pick them out of data
* cut -d allows you to select a delimiter to organize the data
* cut -f allows you to select the text group based on the delimiter