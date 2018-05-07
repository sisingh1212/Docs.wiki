### Beautiful AWK - https://www.youtube.com/watch?v=fCw-xf31M_s
***
go to 

/etc/profile* 
/etc/init.d/*

man bash - very large
help - list of all internal commands
Which does not give any info about internal commands
### /etc/profile - processed when opening a login shell
~/.bash_profile - user specif rpofile



### /etc/bashrc - processed when opening a bash shel

Variables and parameters
Arguments - ls -l /etc - 2 arguments
Options - specific kind of argument --- "-l" is an option
Parameters - 
Variable - Uppercase - better
w* static, argumnet to the scrpt, read
use export to define a variable when u want it to exist in a new shell - export the variable to be available to subshells

bash -x script_name
source a variable from another file use source or '.' such as -    . /bin/sid.sh
example of source /etc/init.d/netconsole or functions
Quoting:
SIngle = '' - if you dont want to be interpreted - want to print something as is

Want to print something with $ - put a backslash or put it in single quotes
STRING Verification
-z ---- i sused to check if a string is empty

[[]] - check specific pattern
Passing argumnets:
$# - number of arguments
$@ - all arguments one by one
$* - All arguments as a single string( used seldom)

/etc/profile - used to start the settings at the login /startup
~/bash_profile - when starting bash

check /etc/init.d/netconsole to see usage of source or "."

open a commnd in  new terminal - gnome terminal -e "command"

command substitution:
s=$(ls -al)
mkdir sid.$(date +%y%d-%m)



### Here Document -- 
cat <<<Enf-of-document 
asascas
asdasdas
###End-of-document
If there is need to enter huge number of data or multiple lines of info we can use here:
wc -l << INFO
Hi Goo 
Awesome
INFO
out put would be 3

### SUBSTITUTION OPERATOR

${VAR:-word} - outputs word , but VAR is not set to word

${VAR:=word} -  outputs word , but VAR is set to word

${VAR:?message} -  outputs message

${VAR:offset:length} - VAR value is not changed, just tweaks the output


### PATTERN MATCHING(28 of 151)

##PATTERN MATCHING
^text - line starts with text
text$ - line ends with text
. matches any single character
* matched 0 to infinite character
\{2\} - matches exactly 2 of the previous character

### cut:
cut -f 2 -d : /etc/passwd |sort -n
sort -n -k3 -t : /etc/passwd

### sed
stream editor
sed -n -5p /etc/passwd
sed -i s/hello/bye/g myfile
sed -i -e '5d' myfile
AWS from GS

###Good use of select for menu see this always prompting command
while true
do
        select TASK in 'Change password' 'run as sudo' 'exit'
        do
                case $s in
                        1) TASK=passwd;;
                        2) TASK="sudo su ";;
                        3) TASK=exit;;
                esac
        echo "Hello"
        sleep 1
        COUNT=$(($COUNT+1))
        echo $COUNT
        if [ "$COUNT" == "4" ]
        then
                $TASK
use :set list or set no list
###bash -x scriptname to see or deubug
+ executing line
++ subshell
notihng - output
### Good example of script for functions -  /etc/init.d/functions 
###Read one init script daily

### Check open ports on linux machines - Network connectiona d routing tables, sockets
netstat -tulpn
### nslookup - Query DN lookup name
### telnet - communicate with other hostnames
### traceroute - Internediary nodes packet is trasferring from host to destination

***
### Adding deleting users
adduser 
 
userdel -r user_name 

visudo and make same setting for the new user for user privilege specification
 
***