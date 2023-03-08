Pull requests that modify the existing the code base are required to follow the [PEP 257 Docstring conventions](https://peps.python.org/pep-0257/) for commenting functions.

The docstring should be properly indented and placed directly underneath the function header. The docstring should include a brief description of what the function does, followed by a list of function arguments, the return value, and the return type for the function. Each function argument should be annotated with the argument's type in parenthesis and a brief description of the what the argument does. Arguments that represent physical measurements should include the specific units that need to be used when invoking the function. Functions that do not have a return type should be annotated as returning void.
 
**Example:**
```python
def distance_in_mm(height):
    """
    Returns distance to an object in mm.
  
    Parameters:
    height (int): Height of the object's bounding box in mm.
  
    Returns:
    float: Distance to an object in mm.
    """
```
Pull requests that modify the existing the code base also need to be linted using the [Pylint linter](https://www.jumpingrivers.com/blog/python-linting-guide/) before submission. Since this project requires the official RoboMaster app for development, you do not have to lint a file before testing it. However, you must lint your files and fix any errors before submitting a pull request.

**Example:**
```
pylint my_script.py

my_script.py:13:0: C0304: Final newline missing (missing-final-newline)
my_script.py:1:0: C0114: Missing module docstring (missing-module-docstring)
my_script.py:3:0: E0401: Unable to import 'pandas' (import-error)
my_script.py:5:0: C0103: Constant name "Captain" doesn't conform to UPPER_CASE naming style (invalid-name)
my_script.py:7:0: C0103: Function name "InitiateWarpSpeed" doesn't conform to snake_case naming style (invalid-name)
my_script.py:7:0: C0116: Missing function or method docstring (missing-function-docstring)
my_script.py:1:0: W0611: Unused numpy imported as np (unused-import)
my_script.py:2:0: W0611: Unused import time (unused-import)
my_script.py:3:0: W0611: Unused pandas imported as pd (unused-import)
my_script.py:2:0: C0411: standard import "import time" should be placed before "import numpy as np" (wrong-import-order)
```

Pull requests that modify the existing code base must also be tested before submission. Code that has not been tested will not be merged into the code base until it has been properly tested.





