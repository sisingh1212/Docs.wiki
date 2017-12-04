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

asdad