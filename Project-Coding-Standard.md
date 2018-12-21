## Here are some of the Coding Standards you should adopt in this project:


### _Creating a new Module in this project_:
```
##### course.py #####
# This is a python module that defines the Course class

#=======================================
#==            IMPORTS LIB            ==
#=======================================
import urllib.request

#=======================================
#==          GLOBAL CONSTANTS         ==
#=======================================
debugging = False

#=======================================
#==            Source Code            ==
#=======================================
print('This would be the standard way to start a new module in this project')


#=======================================
#==       DEBUGGING AND TESTING       ==
#=======================================
if __name__ == '__main__' and debugging:
    print("Debugging Nightmares")


```

### _Coding Standard_
* global VARIABLES are mostly prohibited while global CONSTANTS could be accepted
* modules and functions should be precise and concise. MODULARITY should be considered
* always write code in a way that anticipates CHANGES in the future