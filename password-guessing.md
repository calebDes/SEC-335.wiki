**cewl**
* cewl pulls words from a document that could be used in password
* lab example: cewl -d 1 http://10.0.5.23/bios/frodo -w frodo.txt
* -d followed by a number used in the lab measures the depth  
* -w specifies the output file to write to

**rsmangler**
* rsmangler mangles the assumed passwords to create a bigger list of possible passwords 
* lab example: rsmangler --file samwise.small.txt -x 12 -m 9  -l -s -e -i -p -u  -a --output samwise.mangled.txt
* -x is the maximum password length
* -m is the minimum password length 
* -l is lowercase
* -s swaps cases
* -e adds ed to the end of words
* -i adds ing to the end of words
* -p permutates all the words
* -u makes words upper case
* -a creates acronyms off all the words


**hydra**
* hydra was used to crack the passwords of the users 
* lab example: hydra -l pippin -P pippin.mangled.txt -s 80 -f 10.0.5.21 http-get /secret/
* -l is the login username
* -P is the password file
* -s is the port
* -f exits to command once a password is found

**issues**
* I ran into an issue where I messed up the hydra command at first so I couldn't get any passwords 
* The other issue I had was my password files where to big but after I shrunk them down based on the hits it greatly helped