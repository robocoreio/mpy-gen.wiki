Exports file is used to define all classes, methods and global variables for which bindings should be generated.

Example file:

````
name:myproject
include:myproject.h
namespace:MyProject
num:0x00100000

global:MyClass:class1

class:MyClass
	method:void:print
	method:void:set:int
	method:get:set
endclass
````

Each line consists of the following parts:
  * command
  * arguments

Each part and argument are separated by colon (:).

Commands:
* **name** - defines project name, will be used to file and methods names. This command is mandatory.  
  arguments:
    * name

* **num** - defines base address of generated strings enum. This value must be unique in whole project. This command is mandatory
  arguments:
    * num

* **include** - adds a file to be included via `#include` statement in generated cpp file.
  arguments:
    * file_name

* **namespace** - adds a namespace to be used via `using namespace` statement in generated cpp file.
  arguments:
    * namespace

* **global** - defines new global variable  
  arguments:
    * type
    * name

* **class** - defines new type. Must end with **endclass** command  
  arguments:
    * name
    * [optional] base class1
    * ...
    * [optional] base classN

* **method** - defines new type  
  arguments:
    * return type
    * name
    * [optional] argument type 1
    * ...
    * [optional] argument type N

  [[Defining methods|defining-methods]]