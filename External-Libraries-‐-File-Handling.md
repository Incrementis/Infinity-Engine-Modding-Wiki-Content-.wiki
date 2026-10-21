# File Handling
📚 The library **fileHandling.tph** can be [found here.](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/tree/main/misc/Libraries)

The tests were done with WeiDU v249 64-bit. There is no guarantee that the library works on a WeiDU 32-bit version.

This library is designed to handle files, including creating files. It has the potential to grow as my personal demand for more features increases.

The library has been **tested on Windows 11** and is likely to work on other operating systems, such as Linux and macOS. It may also work on older versions of Windows.


Many variables regarding this library have a prefix `!_`, which has three purposes:

1. To identify the variable as a library variable.
2. To decrease the chances of naming conflicts with other variables.
3. To identify that it is a modvariable from mod-dev Incrementis.

⚠️ It is recommended to use the _"~"_ tildes as found in the code examples. Special characters such as _"!"_ must be within tildes.

## CREATE_FILE
🧭 [Use this link](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/fileHandlingTest/createFile/fileHandlingTest.tp2) for a complete code example.

**Purpose:** Creates a file on a defined location(NOTE: default location is the gamefolder)

The macro saves file in one location:
* `./weidu_external/workspace/!_temporaryFile.tph`

**Usage:** Copy the variable 1 to 1 to somewhere else where you need it and change its value before calling the macro. This macro can not be used in patching.

```javascript
// Macro variable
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

## CHANGE_EXTENSION
Since it's a dimorphic function, it can be used for outer and patching files. To call this function outside of patching, use the keyword `LAF`. To call it inside patching, use the keyword `LPF`.

**Purpose:**

Changes the extension of files with a specific extension (e.g., Audio.ogg to Audio.wav).
The original files are backed up by WeiDU to be restored upon uninstallation.

**Parameters:**

_printBash_ 	➡️ If set to 1, prints debugging information about the current file being processed(optional).

_destructive_	➡️ If set to 1, deletes the original files with the old extension after renaming(optional).

_sourceDir_	➡️ The directory containing the files to be renamed.

_oldExtension_    ➡️ The original file extension to be replaced.

_newExtension_	➡️ The new file extension to be applied.

### Example: Outer
#### Example 1
```javascript
// This will print bash variables (see printBash) and
// deletes the files with the extension ogg while 
// the new files with WAV extensions are retained.
LAF CHANGE_EXTENSION
	INT_VAR
		printBash 	= 1
		destructive 	= 1
	STR_VAR
		sourceDir 	= EVAL ~%MOD_FOLDER%/ogg~
		oldExtension	= ~ogg~
		newExtension	= ~wav~
END
```
🧭 [Use this link](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/fileHandlingTest/changeExtensionOuter/fileHandling.tp2) for a complete code example.

#### Example 2
```javascript
// This will not print bash variables and doesn't
// delete the files with the extension ogg.
// The new files with WAV extensions will be added in the same folder as the ogg files.
LAF CHANGE_EXTENSION
	STR_VAR
		sourceDir 	= EVAL ~%MOD_FOLDER%/ogg~
		oldExtension	= ~ogg~
		newExtension	= ~wav~
END
```
🧭 [Use this link](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/fileHandlingTest/changeExtensionOuter/fileHandling.tp2) for a complete code example.

### Example: Patch
#### Example 1
```javascript
// CREATING ITEM FILE(for testing patch version)
// ----------------------------------------------
CREATE ~ITM~ ~Testfile~
COPY_EXISTING ~Testfile.ITM~ override

// This will print bash variables (see printBash) and
// deletes the files with the extension ogg while 
// the new files with WAV extensions are retained.
LPF CHANGE_EXTENSION
	INT_VAR
		printBash 	= 1
		destructive 	= 1
	STR_VAR
		sourceDir 	= EVAL ~%MOD_FOLDER%/ogg~
		oldExtension	= ~ogg~
		newExtension	= ~wav~
END
```
🧭 [Use this link](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/fileHandlingTest/changeExtensionPatch/fileHandling.tp2) for a complete code example.

#### Example 2
```javascript
// CREATING ITEM FILE(for testing patch version)
// ----------------------------------------------
CREATE ~ITM~ ~Testfile~
COPY_EXISTING ~Testfile.ITM~ override

// This will not print bash variables and doesn't
// delete the files with the extension ogg.
// The new files with WAV extensions will be added in the same folder as the ogg files.
LPF CHANGE_EXTENSION
	STR_VAR
		sourceDir 	= EVAL ~%MOD_FOLDER%/ogg~
		oldExtension	= ~ogg~
		newExtension	= ~wav~
END
```
🧭 [Use this link](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/fileHandlingTest/changeExtensionPatch/fileHandling.tp2) for a complete code example.

## RETRIEVE_NEWLINE
Since it's a dimorphic function, it can be used for outer and patching files. To call this function outside of patching, use the keyword `LAF`. To call it inside patching, use the keyword `LPF`.

**Purpose:**
Retrieves the appropriate newline character sequence based on the detected operating system.
This function abstracts away the platform-specific newline variations (Windows: WNL, macOS: LNL, Linux: LNL)
as defined in the WeiDU documentation, providing a consistent way to handle line endings.

**NOTE:** Constant MNL in WeiDU is (possibly) [outdated](https://en.wikipedia.org/wiki/Newline)!

**Parameters:**
<br>
_newline_ ➡️  Returns the newline

### Example: Outer
```js
// Function call
LAF ~RETRIEVE_NEWLINE~
	RET
		NL = newline
END
```
🧭 [Use this link](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/fileHandlingTest/retrieveNewlineOuter/fileHandlingTest.tp2) for a complete code example.

### Example: Patch
```js
// PATCHING ITEM TESTFILE
// ----------------------
COPY_EXISTING ~Testfile.ITM~ override
	// Function call
	LPF ~RETRIEVE_NEWLINE~
		RET
			NL = newline
	END
```
🧭 [Use this link](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/fileHandlingTest/retrieveNewlinePatch/fileHandlingTest.tp2) for a complete code example.