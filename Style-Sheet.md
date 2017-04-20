------------------------------------------------------------------------

### Revision History
|    Date    |  Version |          Description        |     Author    |
|:----------:|:--------:|:---------------------------:|:-------------:|
| 19/03/2017 |   1.0    |      Document start         |  João Paulo   |
| 19/03/2017 |   2.0    |  Document Construction      |  João Paulo   |
| 20/03/2017 |   3.0    |     Document Adjustment     |  João Paulo   |
| 21/03/2017 |   4.0    |     Adding Menu             |  João Paulo   |
| 10/04/2017 |   5.0    |   Recreating Document Structure | Roger Lenke |
| 15/04/2017 | 6.0 | Adding Comments Section | Roger Lenke |
|20/04/2017| 7.0 | Adding Logging Section | Roger Lenke |
------------------------------------------------------------------------

[1. Code layout](#1-code-layout)       
[2. Comments](#2-comments)    
[3. Logging](#3-logging)  
[4. Tests](#4-tests)    
[5. Imports](#4-imports)    
[6. Template Style](#5-template-style)    
[7. View Style](#7-view-style)     
[8. Model Style](#8-model-style)    
[9. Use of django.conf.settings](#9-use-of-django.conf.settings)     
[10. Decision Structures](#10-decision-structures)     
[11. Miscellaneous](#11-miscellaneous)    

-------------------------------------------------------------------------

### 1. Code layout
#### 1.1 Indentation
* 4 indentation spaces per indentation level.
* Continuation lines should be done using _hanging indent_. When using this, there should be no arguments on the fist line.  

Yes:  
```py
foo = long_function_name(
    var_one, var_two,
    var_three, var_four)`
```  
No:  
```py
foo = long_function_name(
      var_one, var_two,
      var_three, var_four)`
```
```py
foo = long_function_name(var_one, var_two,
      var_three, var_four)`
```
```py
foo = long_function_name(var_one, var_two, var_three, var_four)`
```
* Maximum line-length is 79 characters.

### 2. Comments  
#### 2.1 Variable Comments  
* Comments that specify a variable should start with #, followed by a single space, and end with a period. They should aways be inline, if possbile. If it isn't, they should come one line before the variable.  

Yes:  

```py
x = x + 10 # Integer.
```
```py
# Integer.
x = x + 10
```  

No:  

```py
# Integer
  
x = x + 10
```  

```py
#Integer
x = x + 10
```  

```py  
x = x + 10 #Integer
```  

```py
x = x + 10 # Integer
```
#### 2.2 Code blocks comments  
* Comments that specify a code block should follow the same rules as variables do.  

```py
def NiceFunction(request):
x = x + 10

    # Form Fields.
    username = forms.CharField(label=constants.USERNAME,
                               max_length=constants.USERNAME_MAX_LENGHT)

    email = forms.EmailField(label=constants.EMAIL)

    password = forms.CharField(widget=forms.PasswordInput,
                               label=_('Password'))

    password_confirmation = forms.CharField(widget=forms.PasswordInput,
                                            label=_('Password Confirmation'))
```  

* If the block is too big, consider using a comment to make the ending of the block explicit.  

```py
def OtherFunction():
# Code block that do something very specific.
# .... 
# End of code block.
```  
#### 2.3 Function comments

* Comments that specify a function should be done using """ (docstrings). The starting """ should be in the same line as the start of the comment. They must have a single space after """, and end with a period. The ending """ should be one line after the end of the comment.  

Yes:  

```py
""" Function to do this, 
based on that.
"""
def NiceFunction(request):
# Do something.
```  

No:  

```py
"""Function to do this,
based on that.
"""
def NiceFunction(request):
# Do something.
```  

```py
""" Function to do this,
based on that. """
def NiceFunction(request):
# Do something.
```  

```py
""" Function to do this,
based on that.
"""

def NiceFunction(request):
# Do something.
```  


### 3. Logging

* Every flux and alternative flux that the code can has must have loggings.
* Use loggings on the appropriate level.

```py
# import the logging library
import logging

# Get an instance of a logger
logger = logging.getLogger(__name__)

def my_view(request, arg1, arg):
    ...
    if bad_mojo:
        # Log an error message
        logger.debug('Something went wrong!')
```

### 4. Tests
### 5. Imports
### 6. Template Style
### 7. View Style
### 8. Model Style
### 9. Use of `django.conf.settings`
### 10. Decision Structures
### 11. Miscellaneous
### 12. References
  * [1]: [Django Project Style Guide](https://docs.djangoproject.com/en/1.10/internals/contributing/writing-code/coding-style/)
  * [2]: [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html)