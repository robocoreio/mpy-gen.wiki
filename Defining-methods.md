Method with no arguments and no return value

Exports file: `method:void:reset`  
C++ file: `void Class::reset()`

***

Method with return value

Exports file: `method:int:getState`  
C++ file: `int Class::getState()`

***

Method with return value and one argument

Exports file: `method:int:getValue:int`  
C++ file: `int Class::getValue(int idx)`

***

Method with one mandatory argument and one optional.

Exports file: `method:void:setPower:int:[int]`  
C++ file: `void Class::setPower(int power, int direction = 0)`