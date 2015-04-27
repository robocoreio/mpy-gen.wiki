Currently, mpy-gen supports the following types:
- int
- bool
- byte
- float
- buffer
- custom types

**Custom types**

Currently, custom types are returned via reference, and passed via value.

When returning custom type a '&' must be added at the end of the type. Eg. `method:MyType&:getSth`

**Example methods definitions**

Method with no arguments and no return value

C++ file: `void Class::reset()`  
Exports file: `method:void:reset`

***

Method with return value

C++ file: `int Class::getState()`  
Exports file: `method:int:getState`

***

Method with return value and one argument

C++ file: `int Class::getValue(int idx)`  
Exports file: `method:int:getValue:int`

***

Method with one mandatory argument and one optional.

C++ file: `void Class::setPower(int power, int direction = 0)`  
Exports file: `method:void:setPower:int:[int]`