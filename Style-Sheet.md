------------------------------------------------------------------------

### Revision History
|    Date    |  Version |          Description        |     Author    |
|:----------:|:--------:|:---------------------------:|:-------------:|
| 19/03/2017 |   1.0    |      Document start         |  João Paulo   |
| 19/03/2017 |   2.0    |  Document Construction      |  João Paulo   |
| 20/03/2017 |   3.0    |     Document Adjustment     |  João Paulo   |
| 21/03/2017 |   4.0    |     Adding Menu             |  João Paulo   |
| 10/04/2017 |   5.0    |   Recreating Document Structure | Roger Lenke |


------------------------------------------------------------------------

[1. Code layout](#1-code-layout)       
[2. Comments](#2-comments)    
[3. Tests](#3-tests)    
[4. Imports](#4-imports)    
[5. Template Style](#5-template-style)    
[6. View Style](#6-view-style)     
[7. Model Style](#7-model-style)    
[8. Use of django.conf.settings](#8-use-of-django.conf.settings)     
[9. Decision Structures](#9-decision-structures)     
[10. Miscellaneous](#10-miscellaneous)    

-------------------------------------------------------------------------

### 1. Code layout
#### 1.2 Indentation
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
### 3. Comments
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