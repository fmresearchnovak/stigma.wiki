## SmaliClassDef
An object that represents a smali class definition (a smali file).  Like Java source code, but more strict, each `.smali` file contains exactly one class.


### Instance Variables
* **other_scds** - A dictionary containing other SmaliClassDef objects in this class.  Used as a set (keys are class names (String) and values are SmaliClassDef objects).

* **class_name** - A string representing the fully qualified name of this class.  Example: `Ledu/fandm/enovak/leaks/SimpleLeak$1;`

* **file_name** - The absolute path to the smali file which is represented by this SmaliClassDef object.
Example: `/tmp/apkOutput_56nl2/smali/edu/fandm/enovak/leaks/SimpleLeak$1.smali`

* **header** - A list of strings.  Each string is one line of smali source code.  The header stores annotations and other miscellaneous code at the beginning of smali files.  Include and after the .class directive and before any static and/or instance variables.

* **static_fields** - A list of strings.  Each string is one line of smali source code specifying a _static_ instance variable.  Example: `.field private static final TAG:Ljava/lang/String;`

* **instance_fields** - A list of strings.  Each string is one line of smali source code specifying an instance variable.  Example: `.field private port:Ljava/lang/Integer;`

* **methods** - A list of `SmaliMethodDef` objects.  `SmaliMethodDef` is a custom object representing a method defined in a smali class.  See the documentation below for further details.

* **instrumenter** - A reference to the `Instrumenter` class as defined in `Instrumenter.py`  The instrumenter contains the code that actually inserts new Smali assembly code into the target application.

### Methods

* **__init__(self, file_name)**<br/>
Accepts are file_name (a string) which is a path to a smali file.  Parses the given class filling in the various instance fields of the object with components of the smali class such as instance variables, methods, etc.

* **_get_taint_storage_name_pair(identifier, reg_name)**<br/>
A static, private, helper method used to compute the name of a taint_storage field.  Typically this is a method name (identifier, a string) and a register name (reg_name, a string).  Example: `<init>` and `v2` as input `=> init_v2_TAINT:F` as output.  Returns a tuple containing the full field name `.field public static init_v2_TAINT:F` and the simple name `init_v2_TAINT:F`

* **taint_storage_name(self, method_name, reg_name)**<br/>
<span style="color:red">Deprecated?</span><br/>
A helper method that takes a method name and a register name and creates a location to store a taint value.  In Stigma taint values are stored as public static integer class variables.  The name of the static integer class variable is returned.  <br/>
Example: `scd.taint_storage_name("leakIMEI", "v1") => leakIMEI_v1_TAINT:I`

* **create_taint_field(self, identifier, reg_name="")**<br/>
<span style="color:red">Deprecated</span><br/>
Creates a new field in this class to store taint tag data.

* **create_taint_field_smart(self, calling_method, reg_name="")**<br/>
<span style="color:red">Deprecated</span><br/>
A more sophisticated version of `create_taint_field` which aims to use instance fields for taint tag storage when appropriate instead of always using static fields.  Untested, unused, deprecated.

* **is_function(self, line)**<br/>
A static, helper method that returns true if the given line of smali assembly code is a _call_ to a function (i.e., it begins with "`invoke-`").<br/>
Example: `is_function('const/4 v0, 0x2') => False`<br/>
Example: `is_function('invoke-direct {p0, p1}, Ledu/fandm/enovak/leaks/SimpleLeak;->getData(I)I') => True`

* **is_internal_function(self, line)**<br/>
A helper method that returns true if the given line of smali assembly code is a _call_ to a function that is defined elsewhere in this class.  Future plans: maybe consider if this can be modified to search throughout entire project (and not just in this class).

* **is_external_function(self, line)**<br/>
A helper method that returns true if the given line of smali assembly code is a _call_ to a function that is defined in a different class.  Future plans: maybe consider if this can be modified to search throughout entire project (and not just in this class).

* **instrument(self)**<br/>
Iterates over every line of code in every method defined in this smali class.  Every line is subjected to the instrumenter code defined in `Instrumenter.py`  referred to as "instrumentation plugins." These are actually methods defined in the `Instrumenter` class.  Some smali lines are ignored such as comments, and lines of code which the instrumenter as added.  Such lines can be easily identified because they are of type `SmaliAssemblyInstruction` instead of type `String`.

  Limitations:
  * Code inside try/catch blocks is not instrumented.
  * Methods longer than 32767 lines of code are not not instrumented.

* **\_do_instrumentation_plugins(self, m, idx)**<br/>
A private method (denoted in python with a preceding '\_') method that is used by `instrument(self)`

* **write_to_file(self, class_smali_file)**<br/>
Writes this object out to a `.smali` file.  The parameter class_smali_file (a string) specifies the path to write to.  Note: "w" is used, so a file with the existing name will be over-written.

* **overwrite_to_file(self)**<br/>
A convenience method to explicitly call `write_to_file` passing the file's own existing path.

* **get_num_lines(self)**<br/>
Returns the total number of lines of smali code contained in this smali class.  Includes all instructions, blank lines, compiler directives, etc. (Everything!).

* **verbose(self)**<br/>
Prints to the terminal every line of smali code contained in this smali class.

* **get_num_field_declarations(self)**<br/>
<span style="color:red">Deprecated</span><br/>
Used in attempts to not overflow constant pools.  Returns the number of static and instance fields declared in this class.  Deprecated, this method should not be used to count the size of constant pools, because it does not count references and counts declarations incorrectly.

* **get_num_method_declarations(self)**<br/>
<span style="color:red">Deprecated</span><br/>
Used in attempts to not overflow constant pools.  Returns the number of methods declared in this class.  Deprecated, this method should not be used to count the size of constant pools, because it does not count references and counts declarations incorrectly.

* **_count_references(self, filter_function)**<br/>
<span style="color:red">Deprecated</span><br/>
Used in attempts to not overflow constant pools.  Returns the number of references based on given `filter_function` (a function).  Deprecated, this method should not be used to count the size of constant field pools, because it does not count references correctly.

* **get_num_field_references(self)**<br/>
<span style="color:red">Deprecated</span><br/>
Used in attempts to not overflow constant pools.   Uses `_count_references() to return the number of field references made in this class.  Deprecated, this method should not be used to count the size of constant field pools, because it does not count references correctly.

* **get_num_method_references(self)**<br/>
<span style="color:red">Deprecated</span><br/>
Used in attempts to not overflow constant pools.   Uses `_count_references() to return the number of method references made in this class.  Deprecated, this method should not be used to count the size of constant field pools, because it does not count references correctly.


* **_count_fields(fieldList)**<br/>
<span style="color:red">Deprecated</span><br/>
Used in attempts to not overflow constant pools.  Returns the number of references based on given `fieldList` (a list of smali instructions (list of strings)).  Deprecated, this method should not be used to count the size of constant field pools, because it does not count references correctly.

* **get_num_static_fields(self)**<br/>
<span style="color:red">Deprecated</span><br/>
Used in attempts to not overflow constant pools.   Uses `_count_fields() to return the number of static field references made in this class.  Deprecated, this method should not be used to count the size of constant field pools, because it does not count references correctly.

* **get_num_instance_fields(self)**<br/>
<span style="color:red">Deprecated</span><br/>
Used in attempts to not overflow constant pools.   Uses `_count_fields() to return the number of instance field references made in this class.  Deprecated, this method should not be used to count the size of constant field pools, because it does not count references correctly.

* **get_other_class(self, other_class_name)**<br/>
Returns the `SmaliClassDef` object associated with the given `other_class_name` (a string).  Uses the `other_scds` dictionary.  Returns None (does not throw exception) when SCD is not found.
