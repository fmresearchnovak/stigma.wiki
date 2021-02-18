## SmaliClassDef
An object the represents a smali class definition.  Like Java source code, each `.smali` files contains exactly one class.


### Instance Variables
* **class_name** - A string representing the fully qualified name of this class.  Example: `Ledu/fandm/enovak/leaks/SimpleLeak$1;`

* **header** - A list of strings.  Each string is one line of smali source code.  The header stores annotations and other miscellaneous code at the beginning of smali files.  After the .class directive and before any static and/or instance variables.

* **static_fields** - A list of strings.  Each string is one line of smali source code specifying a _static_ instance variable.  Example: `.field private static final TAG:Ljava/lang/String;`

* **instance_fields** - A list of strings.  Each string is one line of smali source code specifying an instance variable.  Example: `.field private port:Ljava/lang/Integer;`

* **methods** - A list of `SmaliMethodDef` objects.  `SmaliMethodDef` is a custom object representing a method defined in a smali class.  See the documentation below for further details.

* **instrumenter** - A reference to the `Instrumenter` class as defined in `Instrumenter.py`  The instrumenter contains the code that actually inserts new Smali assembly code into the target application.

### Methods
* **taint_storage_name(self, method_name, reg_name)**<br/>
A helper method that takes a method name and a register name and creates a location to store a taint value.  In Stigma taint values are stored as public static integer class variables.  The name of the static integer class variable is returned.  <br/>
Example: `scd.taint_storage_name("leakIMEI", "v1") => leakIMEI_v1_TAINT:I`

* **is_function(self, line)**<br/>
A helper method that returns true if the given line of smali assembly code is a _call_ to a function (begins with "`invoke-`").<br/>
Example: `is_function('const/4 v0, 0x2') => False`<br/>
Example: `is_function('invoke-direct {p0, p1}, Ledu/fandm/enovak/leaks/SimpleLeak;->getData(I)I') => True`

* **is_internal_function(self, line)**<br/>
A helper method that returns true if the given line of smali assembly code is a _call_ to a function that is defined elsewhere in this class.

* **is_external_function(self, line)**<br/>
A helper method that returns true if the given line of smali assembly code is a _call_ to a function that is defined in a different class.

* **instrument(self)**<br/>
Iterates over every line of code in every method defined in this smali class.  Every line is subjected to the instrumenter code defined in `Instrumenter.py`  referred to as "instrumentation plugins." These are actually methods defined in the `Instrumenter` class.  Some smali lines are ignored such as comments, and lines of code which the instrumenter as added.  Such lines can be easily identified because they are of type `SmaliAssemblyInstruction` instead of type `String`.

* **\_do_instrumentation_plugins(self, m, idx)**<br/>
A private method (denoted in python with a preceding '\_') method that is used by `instrument(self)`