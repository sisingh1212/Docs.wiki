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
Combiing lists using extend and +

`http://python101.pythonlibrary.org/chapter3_lists_dicts.html`