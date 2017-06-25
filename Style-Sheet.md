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
|20/04/2017| 8.0 | Adding Imports Section | Roger Lenke |
|20/04/2017| 9.0 | Adding Decision Structures | Roger Lenke |
------------------------------------------------------------------------

[1. Code layout](#1-code-layout)       
[2. Comments](#2-comments)    
[3. Logging](#3-logging)  
[4. Imports](#4-imports)    
[5. Template Style](#5-template-style)    
[6. View Style](#6-view-style)     
[7. Model Style](#7-model-style)    
[8. Use of django.conf.settings](#8-use-of-django.conf.settings)     
[9. Decision Structures](#9-decision-structures)     
[10. Miscellaneous](#10-miscellaneous)    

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
```py
foo = long_function_name(var_one,
                         var_one,
                         var_two,
                         var_three,
                         var_four)`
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
#### 2.4. File comments (HEADERS)
Comments that specify a file should be made using docstrings. The initial  ''' should have a line above the beginning of the comment. The comment begins after an indentation. The end ''' should be one line after the end of the comment.

Yes:  

```py
'''
    Copyright (C) 2017, CodaMais.
    License: GNU General Public License v3.0, see LICENSE.txt
    App: forum
    File: models.py
    Contains all classes related to the forum, it is django's default to keep all models in single file.
'''
``` 

No:  

```py
''' Copyright (C) 2017, CodaMais.
    License: GNU General Public License v3.0, see LICENSE.txt
    App: forum
    File: models.py
    Contains all classes related to the forum, it is django's default to keep all models in single file.
'''
``` 

```py
''' 
Copyright (C) 2017, CodaMais.
License: GNU General Public License v3.0, see LICENSE.txt
App: forum
File: models.py
Contains all classes related to the forum, it is django's default to keep all models in single file.
'''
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

### 4. Imports  
* Imports should be separated in groups: standard library, third-party libraries, other Django components and local Django components.  

Yes:
```py
# standard library
import json
from itertools import chain

# third-party
import bcrypt
```  

No:  
```py
# third-party
import bcrypt

# standard library
import json
from itertools import chain
```
```py
# third-party
import bcrypt
# standard library
import json
from itertools import chain
```
```py
import bcrypt
import json
from itertools import chain
```  
* Multiple imports from the same module should be grouped using parentheses. Use a trailing comma after the last import in this case.  

Yes:  

```py
from django.http.response import (
    Http404, HttpResponse, HttpResponseNotAllowed, StreamingHttpResponse,
    cookie,
)
```
No:  
```py
from django.http.response import (
    Http404, HttpResponse, HttpResponseNotAllowed, StreamingHttpResponse,
    cookie
)
```
```py
from django.http.response import (
    Http404, HttpResponse, HttpResponseNotAllowed, StreamingHttpResponse,
    cookie,)
```
```py
from django.http.response import (Http404, 
    HttpResponse,
    HttpResponseNotAllowed, StreamingHttpResponse,
    cookie,
)
```

### 5. Template Style
### 6. View Style
### 7. Model Style
### 8. Use of `django.conf.settings`
### 9. Decision Structures  

* All decision structures must be finished with an else. If the else is not applicable, create a else with "pass" inside.

Yes:
```py
def NiceFunction(number):
    if number is not 1:
        # Code.
    else:
        # Code
```
```py
def NiceFunction(number):
    if number is not 1:
        # Code.
    else:
        pass
```

No:

```py
def NiceFunction(number):
    if number is not 1:
        # Code.
```


### 11. Miscellaneous
### 12. References
  * [1]: [Django Project Style Guide](https://docs.djangoproject.com/en/1.10/internals/contributing/writing-code/coding-style/)
  * [2]: [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html)