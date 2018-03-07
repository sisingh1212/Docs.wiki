## ### id(variable/object) to check identity of an object

***
### User  dir to get all the menthods associated with a string( in python string is also an object
U can create a string, using dir list all the methods and run help(string_name.method)
>>> help(b.capitalize)
Help on built-in function capitalize:

capitalize(...)
    S.capitalize() -> string

    Return a copy of the string S with only its first character capitalized.
user type(string) to get the details on the string variable
***
### String Slicing
string_1="I like you"
string_1[0:4] ---> yields 0 means start till end -1 ===== 4-1  >>>>>>>>>>>>>>>> I li
string_1[0:-3]------> no calculations reqd >>>>>>>>>>>>>>>>. I like
We can also use indexing on string string_1[0]= I

***
### String substitution
>>> s="poo"
>>> print "He is a great '%s'" % s
He is a great 'poo'
### String substitution  using templates
>>> print("%(lang)s is fun!" % {"lang":"Python"})
Python is fun!

***
### List 
Combining lists using extend and +

`http://python101.pythonlibrary.org/chapter3_lists_dicts.html`


***

### Dictionary
Hash table or hash mapping
my_dict={}
dicti=dict()
my_dict={"one":1,"two":2}
or
my_dict=dict(one=1, two=2)
to find some key in a dictionary or not -  "one" in my_dict  output is true

also



my_dicti.keys() >> one, two and will be a list

use case of using dict in a code is 
- fetching keys: for k in dict:  
          print k   

- keys+values: for k, v in dict.items():  
                  print k,v   
- values: for v in dict.values():  
            print v   
- values based on key: a=dict['a'] 
 
get the value of a key (if key does not exists , this returns none) 
dict.get('a') 
`  
 printing/fetching value from dict and passing as per the keys associated : print ('{a}::: {h}'.format(**d))
***


### COnditional statement
if
if else
if elif else

***

Newline character - n, tab character - t
use "\" to nullify the effects

***

if __name__=="__main"  this statement tells python to run the following code if and only if the program is run as a standalone file

***

Beauty of Break and Continue - 
WHILE -they always take you to the start of while/for loop
Break - to abort no execution after that come out of the loop
Continue - To Skip that flow and go to the start of the loop
 

***
List comprehension
Dict comprehension
>>> my_dict = {1:"dog", 2:"cat", 3:"hamster"}
>>> print( {value:key for key, value in my_dict.items()} )
{'hamster': 3, 'dog': 1, 'cat': 2}

***
Python comes with lots of pre-made code baked in. These pieces of code are known as modules and packages

***
*args and **kwargs
You can also set up functions to accept any number of arguments or keyword arguments by using a special syntax. To get infinite arguments, use *args and for infinite keyword arguments, use **kwargs.

def learn(*sid, **sidd):
	print(sid)
	print(sidd)
	for key, value in sidd.items():
		print "The value of {} is {}".format(key, value)


learn(2,4,5,'b',9,8,b=10)
***
import logging
from mullas import mulla
from logging.handlers import RotatingFileHandler
LOG_FILENAME='samplee.log'
logger=logging.getLogger("sample")
logger.setLevel(logging.DEBUG)
fh=RotatingFileHandler(LOG_FILENAME, maxBytes=2000, backupCount=5)
frmtr=logging.Formatter('%(asctime)s-%(levelname)s-%(message)s')
fh.setFormatter(frmtr)
logger.addHandler(fh)

a=8
logger.debug("set value of 'a' as %i" % (a))
mulla(a)
logger.info("multiply done")

***

Substitution
>>> print("This is {0}".format(good)
... )
This is ssss
>>> 
***
* Best resources  *

- https://jeffknupp.com/blog/


