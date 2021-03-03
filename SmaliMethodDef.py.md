## SmaliMethodDef
An object the represents a smali method definition, which exist inside of a <a href="https://github.com/fmresearchnovak/stigma/wiki/SmaliClassDef.py">SmaliClassDef.py</a>.  Like Java source code, but more strictly, each `.smali` file contains exactly one class and each class contains some methods.

### Instance Variables
* **raw_text** - A list of strings representing the smali assembly code instructions that constitute the body of this function.  These are all the smali lines starting from `.method ...` and ending in `... .end method`.  This includes smali opcodes / instructions as well as compiler directives, comments, blank lines etc.

* **is_in_try_block** - A boolean representing the current state of the parsing loop in SmaliClassDef.instrument()

* **num_jumps** - An integer used to count the number of jumps (branches, etc) instructions that have been added to this method by the instrumentation.  Currently this value should not exceed 20 for sanity purposes (see SmaliMethodDef.make_new_jump_label).  It is used to catch infinite loops and other deadlock issues caused as a result of bugs in the instrumentors.

* **ORIGINAL_LOCAL_NUMER_REGS** - An integer used to represent the number of registers used in this method as set by the `.locals` directive.  This is the original number of local registers, _before_ any instrumentation is done.  It is a constant (final), but python does not have final or constant variables.  

There are three "register numbers"
1) The ORIGINAL_LOCAL_NUMBER_REGS
      This is the number of registers this method had / used before
      any instrumentation
2) The locals_directive_num()
      This is the "max" or total number of unique registers
      the method uses.  If a register is used and free in
      the instrumentation this goes up.  But if it is used
      again, this number would not go up, because the register
      is being RE-used.
      The locals_directive is checked at package time by apktool
3) The reg_number_float
      This is the register number that is ready to be re-used
      If a register is used this goes up, but if it is freed this
      number goes down

* **self.reg_number_float** - An integer used to represent the current 'next' register number that can be used.  This value should not be changed by the programmer.  Instead the programmer should use the `make_new_reg` and `free_reg` methods.  See the comment in the code for further details.  These three methods read and edit the .locals directive line of the containing method.


* **self.scd** - A reference to the containing <a href="https://github.com/fmresearchnovak/stigma/wiki/SmaliClassDef.py">SmaliClassDef.py</a>.

* **self.signature** - A reference to the SmaliMethodSignature.  --FIX ME-- Documentation incomplete.

### Methods ###

* **set_locals_directive(self, new_val)**<br/>
Sets a value for the `.locals` directive in this method.<br/>
Example: `m.set_locals_directive(5)` will write "&nbsp;&nbsp;&nbsp;&nbsp;`.locals 5`" to the first line of the method `m`.

* **get_locals_directive(self)**<br/>
Returns a string; the .local directive line from the method `m`.<br/>
Example: `m.get_locals_directive()` => "&nbsp;&nbsp;&nbsp;&nbsp;`.locals 2`"

* **get_locals_directive_num(self)**<br/>
Returns an integer; the number only from the .local directive line from the method `m`.<br/>
Example: `m.get_locals_directive_num()` => 2

* **get_num_registers(self)**<br/>
Returns an integer; the total number of registers uses in this method.  This includes the local registers, the parameter registers, and appropriate counts registers used for wide types.

* **get_signature(self)**<br/>
Returns the full method signature (a string) from the method `m`.  Consider also getting the signature object via the instance field self.signature.<br/>
Example: `m.get_signature() => ".method public leakIMEI(Landroid/view/View;)V"`

* **get_name(self)**<br/>
Returns only the name of the method signature (a string) from the method `m`.<br/>
Example: `m.get_name() => "leakIMEI"`

* **make_new_reg(self)**<br/>
Creates a new general purpose register for use in this method.  This is generally used in instrumentation to store taint values, but these registers can be used for anything.  The instance variable `reg_number_float` is used to determine the register number and the `.locals` directive is automatically updated appropriately.  Note: fifteen registers in a method seems to be the limit enforced by apktool and the Android OS itself.  Returns a string; the name of the new register.  See comment in the code for further details.<br/>
Example: `m.make_new_reg() => "v6"`

* **free_reg(self)**<br/>
Deallocates or 'frees' a general purpose register that was created by `make_new_reg()`.  Like '`malloc()`' and '`free()`' in C programming every register that is created with `make_new_reg()` should be freed with `free_reg()`.  The `free_reg()` call should be made when the programmer knows that they will no longer use the value of that register for any other purpose in this method.  This method simply decrements the `reg_number_float` value so that this register number is returned again from a call to the `make_new_register()` method in the future (thereby re-using it).  This, ultimately, helps the programmer keep below the sixteen register limit in lengthy methods.  The current `reg_number_float` value (after being decremented) is returned.
Example: `m.free_reg() => "6"`

* **make_new_jump_label(self)**<br/>
Create a new LABEL instruction while keeping track of how many have already been created in this method (using `num_jumps` instance variable).  This is a helper method and may not be necessary if the programmer wants to insert a LABEL instruction.  The value returned is a smali.LABEL object which is equivalent to a string of the form "`:taint_jump_label_0`".<br/>
Example: `m.make_new_jump_label() => smali.LABEL(num)`


* **embed_line(self, position, line)**<br/>
Inserts a new line of smali assembly code into the existing method smali assembly code at `position`.  This method attempts to make inserting code at a position in a way that does not make the index numbers confusing (before and after the insertion is done).  The line pointed to by position is not changed.  The new line `line` is inserted just after `position.` <br/>


Example: `embed_line(18, smali.COMMENT("blah blah"))`

```
BEFORE                                       AFTER

16 const-string v6, "HH:mm:ss"               16 const-string v6, "HH:mm:ss"
17 const/4 v1, 0x0                           17 const/4 v1, 0x0
18 or-int v6, v6, v7                         18 or-int v6, v6, v7
19 if-eqz v0, :cond_3                        19 # blah blah 
20 foo                                       20 if-eqz v0, :cond_3
                                             21 foo
```

* **embed_block(self, position, block)**<br/>
Like `embed_line()` inserts new smali assembly code into existing method smali assembly code.  This method inserts an entire block (a list of smali.AssemblyInstruction objects).

* **embed_block_with_replace(self, position, block)**<br/>
Like `embed_block()` inserts new smali assembly code into existing smali assembly code.  This method inserts an entire block (a list of smali.AssemblyInstruction objects) but it _fully replaces the line in the method at `position`_.


* **\*\_frl()**<br/>
Methods that are incomplete and fundamentally inadequate to fix the register number limit problem described in the paper.  All methods ending in `frl` are deprecated and need to be replaced / re-designed.

* **fix_register_limit_for_line()**<br/>
Deprecated, see above.

* **fix_register_limit()**<br/>
Deprecated, see above.


* **\_\_repr__(self)**<br/>
Gives the 'representation' of this smali method, which is a string; the method signature.  Note: the `__repr__` method is automatically invoked if the object is an element of a list and that list is printed.<br/>
Example: `repr(m) => ".method public leakLoc(Landroid/location/Location;)V"`

* **\_\_str__(self)**<br/>
Converts this SmaliMethodDef object to a string.  Identical implementation to `__repr__`<br/>
Example: `str(m) => ".method public leakLoc(Landroid/location/Location;)V"`<br/>
Example: `print(m) => ".method public leakLoc(Landroid/location/Location;)V"`

* **\_\_eq__(self)**<br/>
Invoked by `==` this method compares this SmaliMethodDef to another SmaliMethodDef to determine if they are logically equivalent.  Only the signature is used to compare the two methods (which should be sufficient).<br/>
Example: `m1 == m2 => True`