------------------------------------------------------------------------

### Revision History
|    Date    |  Version |          Description        |     Author    |
|:----------:|:--------:|:---------------------------:|:-------------:|
| 19/03/2017 |   1.0    |      Document start         |  João Paulo   |
| 19/03/2017 |   2.0    |  Document Construction      |  João Paulo   |
| 20/03/2017 |   3.0    |     Document Adjustment     |  João Paulo   |
| 21/03/2017 |   4.0    |     Adding Menu             |  João Paulo   |


------------------------------------------------------------------------

[1. Appointment](#1-appointment)   
[2. Formating](#2-formating)    
[3. Comments](#3-comments)    
[4. Tests](#4-tests)    
[5. Imports](#5-imports)    
[6. Template Style](#6-template-style)    
[7. View Style](#7-view-style)     
[8. Model Style](#8-model-style)    
[9. Use of django.conf.settings](#9-use-of-django.conf.settings)     
[10. Decision Structures](#11-decision-structures)     
[11. Miscellaneous](#11-miscellaneous)    

-------------------------------------------------------------------------

### 1. Appointment
* #### 1.1. Attributes should be named in low case, with each word separated with an underscore.
  * Example: `variable_example`
* #### 1.2. Attributes must have meaningful and self explanatory names.
* #### 1.3. The methods and parameters should be named in low case, with each word separated with an underscore.
  * Example: `example_of_method()`
* #### 1.4. The name of the method should clearly represent what it does.
* #### 1.5. The classes and interfaces must be named with the first letter in the upper case.
* #### 1.6. Acronyms should be treated as words.

### 2. Formating
* #### 2.1. The code must be indented with spaces, using 4 spaces for each level of indentation.
* #### 2.2. Logical groups must be separated by a line with no content.

### 3. Comments
* #### 3.1. Comments should always have the end point, ".", At the end of the comment.
#### 3.2. Comments must be in the same language that is being used as the default.
* #### 3.3. The beginning of the comment should be done with a capital letter.
* #### 3.4. Must be used # for one-line comments, and for comments with more than one line, the comment must be in the quotation marks that indicate the beginning and end of the comment.
* ##### 3.4.1 Example 1:

```py
def function():
    """
    A test docstring looks like this.
    """                  
 ```

* ##### 3.4.2 Example 2 : 

```py
def function():
#Do something.
```
* #### 3.5. In the tests, the comment should indicate the expected behavior of the test in a concise manner.
* #### 3.6. Use TODO comments for code that is temporary, a short-term solution or good enough, but not perfect.
* #### 3.7. TODO's must include the TODO sequence in upper box, followed by the name of the person who can best provide context on the problem referenced by the TODO in parentheses. Example:

```py
# TODO(John) Change this calculation format.
```

### 4. Tests
* #### 4.1. In tests, use assertRaisesMessage() instead of assertRaises() so you can check the exception message. 

### 5. Imports
* #### 5.1. Imports must be separated into the following groups:
  * Future	                 
  * Standard library	        
  * Third-Party libraries         
  * Django 		         
  * Local Django    	         
  * Try / excepts
* #### 5.2. Sort the rows of each group alphabetically by the module's full name.
* #### 5.3. Put all the import module statements before module import objects in each section.
* #### 5.4. Use absolute imports for other Django components and relative imports for local components.
* #### 5.5. On each line, list the items grouped in uppercase letters before the items in lowercase.
* #### 5.6. Long lines should be broken using parentheses and continuation lines separated by 4 spaces. Include a comma to the right after the last import and place the closing parenthesis on its own line.
* #### 5.7. Use a single blank line between the last import and any module-level code and use two blank lines above the first function or class. Example:
```python
# future
from __future__ import unicode_literals

# standard library
import json
from itertools import chain

# third-party
import bcrypt

 Django
from django.http import Http404
from django.http.response import (
    Http404, HttpResponse, HttpResponseNotAllowed, StreamingHttpResponse,
    cookie,
)

# local Django
from .models import LogEntry

# try/except
try:
    import yaml
except ImportError:
    yaml = None

CONSTANT = 'foo'


class Example(object):
    # ...
```
* #### 5.9. Use convenience imports whenever available. For example, do:
```python
from django.views import View
```
Instead of :
```python
from django.views.generic.base import View
```

### 6. Template Style
* #### 6.1. Place one (and only one) space between the brackets and the present information. Do this:
```py
{{ information }}
```
Instead of :
```py
{{information}}
```

### 7. View Style
* #### 7.1. The first parameter in a display function should be called _request_. Do this:
```python
def my_view(request, foo):
    # ...
```
Instead of : 
```python
def my_view(req, foo):
    # ...
```

### 8. Model Style
* #### 8.1. Field names should be tiny, using underscores instead of camelCase. Example:
Do it:
```python
class Person(models.Model):
    first_name = models.CharField(max_length=20)
    last_name = models.CharField(max_length=40)
```
Instead of :
```python
class Person(models.Model):
    First_name = models.CharField(max_length=20)
    Last_name = models.CharField(max_length=40)
```
* #### 8.2. The Meta class should appear after defining the fields, with a single blank line separating the fields and the class definition. Example:
Do it:
```python
class Person(models.Model):
    first_name = models.CharField(max_length=20)
    last_name = models.CharField(max_length=40)

    class Meta:
        verbose_name_plural = 'people'
```
Instead of :
```python
class Person(models.Model):
    first_name = models.CharField(max_length=20)
    last_name = models.CharField(max_length=40)
    class Meta:
        verbose_name_plural = 'people'
```
Do not do this either:
```python
class Person(models.Model):
    class Meta:
        verbose_name_plural = 'people'

    first_name = models.CharField(max_length=20)
    last_name = models.CharField(max_length=40)
```

* #### 8.3. The order of model inner classes and standard methods should be as follows (noting that these are not all required):
   - All database fields
   - Custom manager attributes
   - Meta Class
   - `def __str __()`
   - `def save()`
   - `def get_absolute_url()`
   - Any custom methods

* #### 8.4. If choices is defined for a given model field, define each choice as a tuple of tuples, with an all-uppercase name as a class attribute on the model. Example:
```python
class MyModel(models.Model):
    DIRECTION_UP = 'U'
    DIRECTION_DOWN = 'D'
    DIRECTION_CHOICES = (
        (DIRECTION_UP, 'Up'),
        (DIRECTION_DOWN, 'Down'),
    )
```

### 9. Use of `django.conf.settings`
* #### 9.1. Modules should not in general use settings stored in django.conf.settings at the top level (i.e. evaluated when the module is imported).

### 10. Decision Structures
* #### 10.1. Always use the false "implicit" if possible.
* #### 10.2. Never use `==` or `! =` To compare singletons like None.Use `is` or` is not`.
* #### 10.3. Never compare a boolean variable with `false` using` == `. Use `if not x` instead.
* #### 10.4. For sequences (strings, lists, tuples), use the fact that empty sequences are false, so use `if not seq:` or `if seq:` instead of `if len (seq):` or `if Not len (seq): `.
* #### 10.5. When manipulating integers, the false implied may involve more risk than benefit (ie, accidental manipulation of None as 0). Compare a value that is known to be an integer (and is not the result of `len ()`) against the integer 0.
* #### 10.6. Examples:
  * Correct:
```python
     if not users:
         print 'no users'

     if foo == 0:
         self.handle_zero()

     if i % 10 == 0:
         self.handle_multiple_of_ten()
```
  * Incorrect:
```python
     if len(users) == 0:
         print 'no users'

     if foo is not None and not foo:
         self.handle_zero()

     if not i % 10:
         self.handle_multiple_of_ten()
```

### 11. Miscellaneous
* #### 11.1. All strings must be marked to be translated.
* #### 11.2. Importing instructions that are no longer in use should be removed when the code is changed.
* #### 11.3 If an unused import must remain for backward compatibility, mark the end of it with `# NOQA`.
* #### 11.4. All blanks to the right of the code should be removed.
* #### 11.5. The maximum length of the line is 80 characters. The exceptions are:
   * Long import declarations.
   * URL's in comments.

### 11. References
  * [1]: [Django Project Style Guide](https://docs.djangoproject.com/en/1.10/internals/contributing/writing-code/coding-style/)
  * [2]: [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html)