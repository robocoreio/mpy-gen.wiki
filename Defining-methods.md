Currently, mpy-gen supports the following types:
- int
- bool
- byte
- float
- buffer
- custom types

**Buffer type**

Buffer type is a way to pass mutable arrays of elements into and out of a method. Examples are shown below.

Buffer type has one of directions:
- in - data are passed to the native function
- out - data are passed from the native function to the script
- inout - data are passed in both directions.

**Custom types**

Custom types are returned and passed via reference.

When using a custom type a '&' must be added at the end of the type. Eg. `method:MyType&:getSth` or `method:void:setSth:MyType&`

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

***

Method with one in-buffer type.

C++ file: `void Class::setData(const uint8_t* data, int len)`  
Exports file: `method:void:setData:buffer[byte,in]`

***

Method with one normal argument and one out-buffer type.

C++ file: `void Class::getBufferData(int index, uint8_t* data, int len)`  
Exports file: `method:void:getBufferData:int:buffer[byte,out]`

***

Method with one inout-buffer type.

C++ file: `void Class::processData(uint8_t* data, int len)`  
Exports file: `method:void:processData:buffer[byte,inout]`

***

Method with one 8-elements length out-buffer type.

C++ file: `void Class::processData(uint8_t data[8])`  
Exports file: `method:void:processData:buffer[byte,out,8]`