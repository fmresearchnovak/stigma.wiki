###  1 "temp_file = tempfile.TemporaryDirectory(prefix="apkOutput_")." Is the previous line creating a temp directory for our new APK file which will be marked with taints?
**Ans,** Our program performs a lot of tasks that should be abstracted away from the user. For example, unpacking an APK into Smali, instrumenting the Smali files, moving Smali files around etc. The temp folder is created in the OS-appropriate temp directory which contains the unpacked apk, to be processed by Stigma. Once the files are processed, the instrumented APK is repackaged and copied into the directory of Stigma. The temp folder is then left for deletion.

### 2 When I ran the test on getFiles and printed each path in relevant path, there were 2835 paths parsed,  whereas the app that I used, had originally only 3 java files, "MainActivity", "RecyclerViewAdapter"  "EditActivityList''. What are all of the other 2800+ .smali files that we are looking at?
**Ans,** The getFiles() methods gets all relevant Smali files from the unpacked APK. These Smali files include the custom Java files (about a dozen Smali files fall under this category) and all the support library Java files packaged with the APK (these make up the rest of the 1000's of Smali file paths you see).

### 3 What is cur_dest in the SmaliClassDef and what exactly are we doing in lines 74-89?
**Ans,** We use the cur_dest as a pointer to whether we are in the static fields or instance fields "section" of the Smali file. We then append the lines to the appropriate SmaliClassDef instance variable, either instance_fields list or static_fields list. Once we enter the method section, we stop appending to those lists and instead create method objects (this is done in the rest of the loop).

### 4 What is ORIGINAL_LOCAL_NUMBER_REGS representing in this class and what exactly is get_locals_directive_num
**Ans,** These are the original (pre-instrumentation) number of registers (specified by the local directive) in the Smali method. The get_locals_directive_num() parses the ".locals [num reg here]" line and gets the number of registers from it.
