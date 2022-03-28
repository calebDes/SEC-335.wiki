**How you determined the versions of the two services exposed by cupcake**
* nmap -sV

**How you dealt with parsing nmap result with nmaptocsv**
* export it to a file and set delimiter "-d"

**The techniques you used to invoke remote code execution**
* using curl 

**The generation of a list of passwords and subsequent ssh bruteforce**
* find the name of the user do a case insensitive search of the name against the rockyou.txt file

**Transfer of files using python and wget**
* create a python server and use wget on the server and grab the file that is needed

**Compiling and running a privilege escalation exploit (It can be different than the demo!)**
* wasn't able to after the new kali box was created