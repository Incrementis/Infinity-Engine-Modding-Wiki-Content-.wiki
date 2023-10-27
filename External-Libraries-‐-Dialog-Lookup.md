# Dialog.tlk Functionalities
📚 The library **dialogTlkFunctionalities.tph** can be [found here.](#)

This library is designed to offer functionalities regarding file **dialog.tlk**. It has the potential to grow as my personal demand for more features increases.

The library has been **tested on Windows 11** and is likely to work on other operating systems, such as Linux and macOS. It may also work on older versions of Windows.


Most variables regarding this library have a prefix `!_`, which has three purposes:

1. To identify the variable as a library variable.
2. To decrease the chances of naming conflicts with other variables.
3. To identify that it is a modvariable from mod-dev Incrementis.

⚠️ It is recommended to use the _"~"_ tildes as found in the code examples. Special characters such as _"!"_ must be within tildes.

## HIGHEST_STR_REF_BY_COUNTING
Since it's a dimorphic function, it can be used for outer and patching files.

**Purpose:** Calculates the highest strref value in dialog.tlk by iteratively counting through the file.

**Parameters:**

_strRef_ ➡️ The highest strref value in dialog.tlk

### Example 1: Outer
```javascript
// -- Gets highest stringref value(dialog.tlk)
LAF HIGHEST_STR_REF_BY_COUNTING 
	RET
		max = strRef
END

// Prints maximum number of strrefs in dialog.tlk
PRINT ~%max%~
```
🧭 [Use this link](#) for a complete code example.

### Example 2: Patch

```javascript
// Creates a dummy item file
CREATE ~ITM~ ~Testfile~

// Uses the dummy file for patching
COPY_EXISTING ~Testfile.ITM~ ~%MOD_FOLDER%

// Gets highest stringref value(dialog.tlk)
LPF HIGHEST_STR_REF_BY_COUNTING 
	RET
		max = strRef
END
// Prints maximum number of strrefs in dialog.tlk
PATCH_PRINT ~%max%~

```
🧭 [Use this link](#) for a complete code example.