# File Handling
📚 The library **fileHandling.tph** can be [found here.](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/tree/main/misc/Libraries)

This library is designed to handle files, including creating files. It has the potential to grow as my personal demand for more features increases.

The library has been **tested on Windows 11** and is likely to work on other operating systems, such as Linux and macOS. It may also work on older versions of Windows.


Most variables regarding this library have a prefix `!_`, which has three purposes:

1. To identify the variable as a library variable.
2. To decrease the chances of naming conflicts with other variables.
3. To identify that it is a modvariable from mod-dev Incrementis.

⚠️ It is recommended to use the _"~"_ tildes as found in the code examples. Special characters such as _"!"_ must be within tildes.

## CREATE_FILE
🧭 [Use this link](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/fileHandlingTest/createFile/fileHandlingTest.tp2) for a complete code example.

**Purpose:** Creates a file on a defined location(NOTE: default location is the gamefolder)

The macros saves file in one location:
* `./weidu_external/workspace/!_temporaryFile.tph`

**Usage:** Copy the variable 1 to 1 to somewhere else where you need it and change its value before before calling the macro. This macro can not be used in patching.

```javascript
// Macros variable
OUTER_SPRINT ~!_filename~ ~!_NULL~
```

**Parameters:**

_!\_filename_ ➡️  The name of the file or the path including the file(e.g. "weidu_external/workspace/filename.tph")

### **Example 1: Creates a file without extension**
```javascript
// This will create a file without an extension in the game folder.
OUTER_SPRINT ~!_filename~ ~1~
LAM CREATE_FILE
```
It is then possible to fill the file with content, e.g.:
```javascript
// This will create a file without an extension in the game folder.
OUTER_SPRINT ~!_filename~ ~1~
LAM CREATE_FILE
// This will append content to the file
APPEND_OUTER ~./1~ ~~~~~PRINT ~HELLO WOLRD!~ ~~~~~	
// Includes file, so "HELLO WORLD" can be printed.
INCLUDE ~./1~
```

### Don't Use `./`
⚠️ It is recommended not to use `./` within filename like `OUTER_SPRINT ~!_filename~ ~./1~`. Under certain circumstances, this can also lead to the file being written to the backup folder and an error during uninstallation. It seems to have been uninstalled correctly, but with an error message.
For reproducibility, here is an example (note that the error occurs in combination with `APPEND_OUTER`):
```javascript
// This will create a file without an extension in the game folder.
OUTER_SPRINT ~!_filename~ ~./1~
LAM CREATE_FILE
// This will append content to the file
APPEND_OUTER ~./1~ ~~~~~PRINT ~HELLO WOLRD!~ ~~~~~	
// Includes file, so "HELLO WORLD" can be printed.
INCLUDE ~./1~
```

### **Example 2: Creates a file with the extension in the specified folder**
```javascript
// This will create a file with an extension in a specific folder/path.
OUTER_SPRINT ~!_filename~ ~weidu_external/%MOD_FOLDER%/1.tph~
LAM CREATE_FILE
```
It is then possible to fill the file with content, e.g.:
```javascript
// This will create a file with an extension in a specific folder/path.
OUTER_SPRINT ~!_filename~ ~weidu_external/%MOD_FOLDER%/1.tph~
LAM CREATE_FILE
// This will append content to the file
OUTER_SPRINT text ~HELLO WORLD!~
APPEND_OUTER ~./weidu_external/%MOD_FOLDER%/1.tph~ ~~~~~PRINT ~%text%~ ~~~~~	
// Includes file, so "HELLO WORLD" can be printed.
INCLUDE ~./weidu_external/%MOD_FOLDER%/1.tph~
```

### **Example 3: Integer as file name**

It is possible to use an `OUTER_SET` value to create a file:

```javascript
// This will create a file without an extension in the game folder.
OUTER_SET ~!_filename~ = 2
LAM CREATE_FILE
```