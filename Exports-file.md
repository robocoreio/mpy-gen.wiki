Exports file is used to define all classes, methods and global variables for which bindings should be generated.

Example file:

````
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