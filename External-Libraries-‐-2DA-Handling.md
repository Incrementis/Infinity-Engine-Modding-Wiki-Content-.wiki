# 2daHandling

📚 The library **2daHandling.tph** can be [found here.](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/tree/main/misc/Libraries)

The tests were done with WeiDU v249 64-bit. There is no guarantee that the library works on a WeiDU 32-bit version.

This library is designed to handle specific 2da type of files. It has the potential to grow as my personal demand for more features increases.

The library has been **tested on Windows 11** and is likely to work on other operating systems, such as Linux and macOS. It may also work on older versions of Windows.

## ADD_ITEMTYPE_IN_2DA
Since it's a dimorphic function, it can be used for outer and patching files.
To call this function outside of patching, use the keyword `LAF`. To call it inside patching, use the keyword `LPF`.

🔖 **Note:** 
I've done some testing on the slot types in the inventory and the results are saved in a list. This might help to understand what number is needed for the _inventorySlotType_ parameter. A list for **BG:EE**, **BG2:EE** and **IWD:EE** can be [found here](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Itemslot%20Types/Itemslot%20types.pdf).
**itemtype.2da** only exists for **BG(2)EE, IWDEE** and although it exists for **PSTEE**, the 2da list is unordered. Nevertheless The code now also works for **PSTEE itemtype.2da**. The new line entry is correct, but has not been tested in the game, but with **NI**.


**Purpose:** 
Adds a calculated new item type into the _itemtype.2DA_

**Parameters:**

_inventorySlotType_ ➡️ Defines which slot type in inventory an item has.This is an integer value.

_soundGrab_ ➡️ Defines the sound file name when the item is grabed. This has to be a string value with max 8 characters.No file extension is needed(e.g. "mySound" and not "mySound.wav").

_soundDrop_ ➡️ Defines the sound file name when the item is dropped(released). This has to be a string value with max 8 characters. No file extension is needed(e.g. "mySound" and not "mySound.wav").

_typeNumber_ ➡️ Returns a calculated value of the new type. This value is needed to reference the new item type to an item.


### Example 1: Outer
```javascript
// Testvariables
OUTER_SET MyInventorySlotType = 35
OUTER_SPRINT MySoundGrab  ~GAM_40A~
OUTER_SPRINT MySoundDrop  ~GAM_40B~

// Writes a new item type into the itemtype.2da and returns the reference value.
LAF ADD_ITEMTYPE_IN_2DA
		INT_VAR
			inventorySlotType 	= ~%MyInventorySlotType%~
		STR_VAR
			soundGrab		= EVAL ~%MySoundGrab%~
			soundDrop		= EVAL ~%MySoundDrop%~
		RET
			myNewType 		= typeNumber
END

PRINT ~%myNewType%~


// PATCHING ITEM TESTFILE
// ----------------------
COPY_EXISTING ~Testfile.ITM~ override
// Writes the new item type into the newly created ITM file.
WRITE_SHORT 0x001c	~%myNewType%~
BUT_ONLY
```

🧭 [Use this link](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/2daHandling/AddItemTypeIn2daOuter/setup-2daHandling.tp2) for a complete code example.



### Example 2: Patch
```javascript
// PATCHING ITEM TESTFILE
// ----------------------
COPY_EXISTING ~Testfile.ITM~ override

	// Testvariables
	SET MyInventorySlotType = 35
	SPRINT MySoundGrab  ~GAM_40A~
	SPRINT MySoundDrop  ~GAM_40B~

	// Writes a new item type into the itemtype.2da and returns the reference value.
	LPF ADD_ITEMTYPE_IN_2DA
			INT_VAR
				inventorySlotType 	= ~%MyInventorySlotType%~
			STR_VAR
				soundGrab		= EVAL ~%MySoundGrab%~
				soundDrop		= EVAL ~%MySoundDrop%~
			RET
				myNewType 		= typeNumber
	END

	PATCH_PRINT ~%myNewType%~

	// Writes the new item type into the newly created ITM file.
	WRITE_SHORT 0x001c	~%myNewType%~
BUT_ONLY
```

🧭 [Use this link](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/2daHandling/AddItemTypeIn2daPatch/setup-2daHandling.tp2) for a complete code example.

### Testing
Testing whether the ITM file has the correct item type can be tested using Near Infinity (see image below as an example).
![Testresult AddItemTypeIn2da with NI is missing!](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/2daHandling/Testresult%20AddItemTypeIn2da%20with%20NI.png)

## CREATE_READINGSEQUENCE_2DA
This is [Action-Function](https://weidu.org/~thebigg/README-WeiDU.html#DEFINE_ACTION_FUNCTION), this means that it can only be used outside of patching. To call this function outside of patching, use the keyword `LAF`.

The fuction saves file in one location:
* `./weidu_external/workspace/!_temporaryFile.2da`

👀 **NOTE:**
After uninstalling, WeiDU gives an error for each read sequence 2da file created. Here is an example of error output:
```
Install Component [Testing 2daHandling lib]?
[R]e-Install, [N]o Change or [U]ninstall or [Q]uit? u

Removing [Testing 2daHandling lib] (component #0)
Will uninstall   4 files for [2DAHANDLING/SETUP-2DAHANDLING.TP2] component 0.
ERROR: error copying [weidu_external\2daHandling\backup\/0/Regul2DA.2da]
ERROR: error copying [weidu_external\2daHandling\backup\/0/Dict2DA.2da]
Uninstalled      4 files for [2DAHANDLING/SETUP-2DAHANDLING.TP2] component 0.


SUCCESSFULLY REMOVED [Testing 2daHandling lib] (component #0)

Press ENTER to exit.
```
Despite the errors, the uninstallation is successful and the files are deleted from the backup folder as expected.


**Purpose:**

Creates a Reading Sequence 2DA file. It is basically a simplified "chapter 2da" file with stricter limitations. Refer to [this forum thread](https://www.gibberlings3.net/forums/topic/38904-what-do-the-elements-of-chapterxxx2da-mean/) for a deeper "chapter 2da" explanation.

The abstract 2da format which the function creates is as follows:
```
2DA     V1.0
<background image>
       	 0       1       2       3	....
SWITCH  DEFAULT DEFAULT DEFAULT DEFAULT ....
DEFAULT <strref><strref><strref><strref>....
```

**Parameters:**

_2daLocation_ ➡️ Path to create the 2da file. Default is the game's override folder.	

_2daFilename_ ➡️ Name of the 2da file. This has to be a string value with max 8 characters. No file extension is needed(e.g. "myRESQ00" and not "myRESQ00.2da").

_bgImage_ ➡️ Name of the background image. This has to be a string value with max 8 characters. No file extension is needed(e.g. "myBgImg" and not "myBgImg.MOS").

_strrefArray_ ➡️  Array containing all string references (strrefs) in the correct order for the "DEFAULT" row.

### Example 1: Outer
```javascript
// Argument for the parameter
OUTER_SPRINT backgroundImage  ~NONE~

// Defines a regular array of string references
ACTION_DEFINE_ARRAY strrefsRegular 
BEGIN
  10
  100
  1000
  10000
END

// Creates a reading sequence 2DA file using the regular array of string references
LAF CREATE_READINGSEQUENCE_2DA 
	STR_VAR
		2daFilename	= "Regul2DA"
		bgImage 	= EVAL "%backgroundImage%"
		strrefArray 	= "strrefsRegular"
END

```

Content of "**Regul2DA.da**" after creation is:

```
2DA     V1.0
NONE
        0       1       2       3
SWITCH  DEFAULT DEFAULT DEFAULT DEFAULT
DEFAULT 10      100     1000    10000
```

An [associative array](https://weidu.org/~thebigg/README-WeiDU.html#DEFINE_ASSOCIATIVE_ARRAY) can also be used as an array, but for this the keys must be numbered from 0 to x, where x is a non-negative number (see the following link below for an example).

🧭 [Use this link](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/2daHandling/CreateReadingsequence2daOuter/setup-2daHandling.tp2) for a complete code example.

### Don't use `./`

⚠️ It is recommended not to use ./ within "**2daLocation**" like `~2daLocation~ = ~./override~`. Under certain circumstances, this can also lead to the file being written to the backup folder and an error during uninstallation. The same issue can be found [here](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/wiki/External-Libraries-%E2%80%90-File-Handling#dont-use-).

**Error output example:**
```
Using .\lang\en_us\dialog.tlk

Install Component [Testing 2daHandling lib]?
[R]e-Install, [N]o Change or [U]ninstall or [Q]uit? u

Removing [Testing 2daHandling lib] (component #0)
Will uninstall   4 files for [2DAHANDLING/SETUP-2DAHANDLING.TP2] component 0.
ERROR: error copying [weidu_external\2daHandling\backup\/0/Regul2DA.2da]
ERROR: error copying [weidu_external\2daHandling\backup\/0/Dict2DA.2da]
Uninstalled      4 files for [2DAHANDLING/SETUP-2DAHANDLING.TP2] component 0.


SUCCESSFULLY REMOVED [Testing 2daHandling lib] (component #0)

Press ENTER to exit.
```

## ADD_CONVERSABLE_ITEM_IN_2DA
Since it's a dimorphic function, it can be used for outer and patching files. To call this function outside of patching, use the keyword `LAF`. To call it inside patching, use the keyword `LPF`.

**Purpose:**

Adds a conversable item(such as Lilarcor) into the ITEMDIAL.2DA.

**Parameters:**

_strref_ 	➡️  	This is a string reference from dialog.tlk that 
			references to the text for the button in the item's description windows.

_itemName_ 	➡️ 	This is the filename of the item with which a conversation is possible (Tag is set to Conversable).

_dialogFile_ 	➡️ 	(Optional) The filename of the dialogue file for the item. If not provided, 
               	        the "itemName" will be used as the dialogue filename.

### Example 1: Outer
```javascript
// ---TEST 1
// This adds itemA as item name and dialog file.
LAF ADD_CONVERSABLE_ITEM_IN_2DA
	INT_VAR
		strref 		= 25931
	STR_VAR
		itemName 	= "itemA"
END


// ---TEST 2
// This will allow to define an individual dialog file.
LAF ADD_CONVERSABLE_ITEM_IN_2DA
	INT_VAR
		strref 		= 25931
	STR_VAR
		itemName 	= "itemB"
		dialogFile	= "myDialog"
END
```
🧭 [Use this link](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/2daHandling/AddConversableItemIn2daOuter/setup-2daHandling.tp2) for a complete code example.

### Example 1: Patch
```javascript
// PATCHING ITEM TESTFILE
// ----------------------
COPY_EXISTING ~Testfile.ITM~ override
// ---TEST 1
// This adds itemA as item name and dialog file.
LPF ADD_CONVERSABLE_ITEM_IN_2DA
	INT_VAR
		strref 		= 25931
	STR_VAR
		itemName 	= "itemA"
END


// ---TEST 2
// This will allow to define an individual dialog file.
LPF ADD_CONVERSABLE_ITEM_IN_2DA
	INT_VAR
		strref 		= 25931
	STR_VAR
		itemName 	= "itemB"
		dialogFile	= "myDialog"
END
```
🧭 [Use this link](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/2daHandling/AddConversableItemIn2daPatch/setup-2daHandling.tp2) for a complete code example.
