# Dialog.tlk Functionalities
📚 The library **dialogTlkFunctionalities.tph** can be [found here.](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/tree/main/misc/Libraries)

The tests were done with WeiDU v249 64-bit. There is no guarantee that the library works on a WeiDU 32-bit version.

This library is designed to offer functionalities regarding file **dialog.tlk**. It has the potential to grow as my personal demand for more features increases.

The library has been **tested on Windows 11** and is likely to work on other operating systems, such as Linux and macOS. It may also work on older versions of Windows.


Many variables regarding this library have a prefix `!_`, which has three purposes:

1. To identify the variable as a library variable.
2. To decrease the chances of naming conflicts with other variables.
3. To identify that it is a modvariable from mod-dev Incrementis.

⚠️ It is recommended to use the _"~"_ tildes as found in the code examples. Special characters such as _"!"_ must be within tildes.

## 🛑 HIGHEST_STR_REF_BY_COUNTING(Deprecated)

Use [WeiDU's NEXT_STRREF](https://weidu.org/~thebigg/README-WeiDU.html#NEXT_STRREF) instead to determine the highest strref!

⚠️ WARNING:

This function works correctly for the **en_US** installation of the Enhanced Edition games, as they only have a **dialog.tlk** file in the "_lang_" folder.
For the other languages, e.g. **de_DE**(German) the "_lang_" game folder contains two **dialog.tlk** files. This causes the "**HIGHEST_STR_REF_BY_COUNTING**" function to return twice the strref value, which is an incorrect value.

Since it's a dimorphic function, it can be used for outer and patching files.
To call this function outside of patching, use the keyword `LAF`. To call it inside patching, use the keyword `LPF`.

**Purpose:** Calculates the highest strref value in **dialog.tlk** by iteratively counting through the file.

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
🧭 [Use this link](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/dialogTLKtest/highestStrRefByCntOuter/dialogTLKtest.tp2) for a complete code example.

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
🧭 [Use this link](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/dialogTLKtest/highestStrRefByCntPatch/dialogTLKtest.tp2) for a complete code example.

## RESOLVE_STR_REF_WITH_STRINGS
Since it's a dimorphic function, it can be used for outer and patching files.
To call this function outside of patching, use the keyword `LAF`. To call it inside patching, use the keyword `LPF`.

The function saves files in two locations:
* `./weidu_external/workspace/!_TemporaryResolveStrRef.tph`
* `./weidu_external/%MOD_FOLDER%/temp/values/!_TemporaryResolveStrRef.tph`


**Purpose:** Like RESOLVE_STR_REF, but takes only string values to resolve text and soundfile names.

**Parameters:**

_text_ ➡️ The Text found in dialog.tlk

_sound_ ➡️ The name of the soundfile without ".wav" found in the dialog.tlk. Not more than 8 characters are allowed.

_strRef_ ➡️ The string reference number which is found(Return value)


### Example 1: Outer
```javascript
// This will add to a specific strref the text "Hello" 
// and the sound file "World!.wav"
LAF RESOLVE_STR_REF_WITH_STRINGS
	STR_VAR
		text = ~Hello~
		sound = ~World!~
	RET
		refValue = strRef
END

PRINT ~%refValue%~
```
🧭 [Use this link](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/dialogTLKtest/resStrRefwithStringsOuter/dialogTLKtest.tp2) for a complete code example.

### Example 2: Patch

```javascript
// Creates a dummy item file
CREATE ~ITM~ ~Testfile~

// Uses the dummy file for patching
COPY_EXISTING ~Testfile.ITM~ ~%MOD_FOLDER%

// This will add to a specific strref the text "Hello" 
// and the sound file "World!.wav"
LPF RESOLVE_STR_REF_WITH_STRINGS
	STR_VAR
		text = ~Hello~
		sound = ~World!~
	RET
		refValue = strRef
END

PATCH_PRINT ~%refValue%~

```
🧭 [Use this link](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/dialogTLKtest/resStrRefwithStringsPatch/dialogTLKtest.tp2) for a complete code example.

### Example 3: No sound file
Setting the `sound` parameter to  `~~` is equivalent to calling [`RESOLVE_STR_REF`](https://weidu.org/~thebigg/README-WeiDU.html#RESOLVE_STR_REF) on the text, meaning that the text will be displayed/registered without a sound file.

```javascript
// This will add to a specific strref the text "Hello" 
// and no sound file.
LAF RESOLVE_STR_REF_WITH_STRINGS
	STR_VAR
		text = ~Hello~
		sound = ~~
	RET
		refValue = strRef
END

PRINT ~%refValue%~
```

## STR_SET_EVAL_WITH_STRINGS
Since it's a dimorphic function, it can be used for outer and patching files.
To call this function outside of patching, use the keyword `LAF`. To call it inside patching, use the keyword `LPF`.

Since this feature modifies the entire **dialog.tlk** file at a specific location, it is highly recommended to use this feature responsibly. Otherwise, the text in the game may be corrupted.

The function saves files in two locations:
* `./weidu_external/workspace/!_TemporaryStringSetEvaluate.tph`
* `./weidu_external/%MOD_FOLDER%/temp/values/!_TemporaryStringSetEvaluate.tph`


**Purpose:** Like [STRING_SET_EVALUATE](https://weidu.org/~thebigg/README-WeiDU.html#STRING_SET_EVALUATE), but takes only string values to resolve text and soundfile names.

**Parameters:**

_text_ ➡️ The text that will be replaced at the strref position in dialog.tlk

_sound_ ➡️ The name of the soundfile without e.g. ".wav" found in the dialog.tlk 

_strRef_ ➡️ The stringref index value used as the position in dialog.tlk


### Example 1: Outer
```javascript
// This will add to a specific strref the text "Become Ladder!" 
// and the sound file name "!_DEMBb.wav"
LAF RESOLVE_STR_REF_WITH_STRINGS
	STR_VAR
		text = ~Become Ladder!~
		sound = ~!_DEMBb~
	RET
		refValue = strRef
END

// Prints strref which of text "Become Ladder!" and soundfile "!_DEMBb.wav"
PRINT ~BEFORE(refValue):%refValue%~


// Repairs the text in dalog.tlk
LAF STR_SET_EVAL_WITH_STRINGS
INT_VAR
	strref 	= refValue
STR_VAR
	text 	= ~Becoming Leader!~
	sound	= ~!_DEMBb~
END
```
🧭 [Use this link](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/dialogTLKtest/strSetEvalWithStrOuter/dialogTLKtest.tp2) for a complete code example.

### Example 2: Patch

```javascript
// Creates a dummy item file
CREATE ~ITM~ ~Testfile~

// PATCHING ITEM TESTFILE
// ----------------------
COPY_EXISTING ~Testfile.ITM~ ~%MOD_FOLDER%~
// This will add to a specific strref the text "Become Ladder!" 
// and the sound file name "!_DEMBb.wav"
LPF RESOLVE_STR_REF_WITH_STRINGS
	STR_VAR
		text = ~Become Ladder!~
		sound = ~!_DEMBb~
	RET
		refValue = strRef
END
// Prints strref which of text "Become Ladder!" and soundfile "!_DEMBb.wav"
PATCH_PRINT ~BEFORE(refValue):%refValue%~

// Repairs the text in dalog.tlk
LPF STR_SET_EVAL_WITH_STRINGS
INT_VAR
	strref 	= refValue
STR_VAR
	text 	= ~Becoming Leader!~
	sound	= ~!_DEMBb~
END
```
🧭 [Use this link](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/dialogTLKtest/strSetEvalWithStrPatch/dialogTLKtest.tp2) for a complete code example.