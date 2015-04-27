Exports file is used to define all classes, methods and global variables for which bindings should be generated.

Example file:

````
name:myproject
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