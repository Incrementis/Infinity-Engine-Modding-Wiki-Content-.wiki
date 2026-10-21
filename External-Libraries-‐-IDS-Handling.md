# IdsHandling

📚 The library **IdsHandling.tph** can be [found here.](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/tree/main/misc/Libraries)

The tests were done with WeiDU v249 64-bit. There is no guarantee that the library works on a WeiDU 32-bit version.

This library is designed to handle specific Ids type of files. It has the potential to grow as my personal demand for more features increases.

The library has been **tested on Windows 11** and is likely to work on other operating systems, such as Linux and macOS. It may also work on older versions of Windows.

## ADD_ITEMCATEGORY_IN_IDS
Since it's a dimorphic function, it can be used for outer and patching files.
To call this function outside of patching, use the keyword `LAF`. To call it inside patching, use the keyword `LPF`.

🔖**NOTE:** _itemcat.ids_ only exists for BG(2)EE, IWDEE and PSTEE.The labels within the _itemcat.ids_ are hidden from players and are for internal game use only. They are specifically employed by the [`HasItemCategory(O:Object*,I:Itemtype*ITEMCAT,I:Equipped*BOOLEAN)`](https://gibberlings3.github.io/iesdp/scripting/triggers/bgeetriggers.htm#0x40E8) function, which is referenced in several SoD scripts. To maintain style uniformity, all existing labels are in uppercase. It also makes sense to use a modder-dev prefix to define a name so it can be easily identified.



**Purpose:**
Adds an item category to the **itemcat.ids** file. 
This function is useful in conjunction with [ADD_ITEMTYPE_IN_2DA](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/wiki/External-Libraries-%E2%80%90-2DA-Handling#add_itemtype_in_2da) as it adds a calculated new item type number into **itemtype.2da**. The generated item type number can then be used as an argument for the _typeNumber_ parameter.

**Parameters:**

_typeNumber_ ➡️ The unique numerical identifier for the item category, corresponding to the item type number in **itemtype.2da**.

_categoryName_ ➡️ The descriptive name of the item category (e.g., "_POTION_").

### Example 1: Outer
```javascript
// Testvariables
OUTER_SET myTypeNumber 		= 700
OUTER_SPRINT myCategoryName 	~NCHAKU~ // E.g. Nunchaku

// Adds the value 700 and NCHAKU into itemcat.ids last row.
LAF ~ADD_ITEMCATEGORY_IN_IDS~
	INT_VAR
		typeNumber 	= ~%myTypeNumber%~
	STR_VAR
		categoryName	= EVAL ~%myCategoryName%~
END
```
🧭 [Use this link](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/IdsHandling/AddItemcategoryInIdsOuter/setup-IdsHandling.tp2) for a complete code example.

### Example 2: Patch
```javascript
// Testvariables
OUTER_SET myTypeNumber 		= 700
OUTER_SPRINT myCategoryName 	~NCHAKU~ // E.g. Nunchaku

// PATCHING ITEM TESTFILE
// ----------------------
COPY_EXISTING ~Testfile.ITM~ override
	// Adds the value 700 and NCHAKU into itemcat.ids last row.
	LPF ~ADD_ITEMCATEGORY_IN_IDS~
		INT_VAR
			typeNumber 	= ~%myTypeNumber%~
		STR_VAR
			categoryName	= EVAL ~%myCategoryName%~
	END
	
BUT_ONLY
```
🧭 [Use this link](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/IdsHandling/AddItemcategoryInIdsPatch/setup-IdsHandling.tp2) for a complete code example.

### Testing
Testing whether the itemcat.ids has the correct item type name and number can be tested using Near Infinity (see image below as an example).
![Image is missing!](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/IdsHandling/Testresult%20ADD_ITEMCATEGORY_IN_IDS%20with%20NI.png) 

## READ_ITEMCATEGORY_ID_FROM_IDS
Since it's a dimorphic function, it can be used for outer and patching files.
To call this function outside of patching, use the keyword `LAF`. To call it inside patching, use the keyword `LPF`.

**Purpose:**
Reads a specific category ID from **itemcat.ids** file.

**Parameters:**

_categoryName_ ➡️ The item type/category name which is searched for.

_typeNumber_ ➡️ Returns reference number of the specific item type.
               	This value is needed to reference the new item type to an item.

### Example 1: Outer
```javascript
OUTER_SPRINT myCategoryName ~PoTION~ // Case sensitive is ignored

// Reads from the itemcat.ids and returns the value of that specific category.
LAF READ_ITEMCATEGORY_ID_FROM_IDS
	STR_VAR
		categoryName = EVAL ~%myCategoryName%~
	RET
		myTypeNumber = typeNumber
END

PRINT ~myTypeNumber:%myTypeNumber%~
```
🧭 [Use this link](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/IdsHandling/ReadItemcategoryIdFromIdsOuter/setup-IdsHandling.tp2) for a complete code example.

### Example 2: Patch
```javascript
OUTER_SPRINT myCategoryName ~PoTION~ // Case sensitive is ignored

// PATCHING ITEM TESTFILE
// ----------------------
COPY_EXISTING ~Testfile.ITM~ override
	// Reads from the itemcat.ids and returns the value of that specific category.
	LPF READ_ITEMCATEGORY_ID_FROM_IDS
		STR_VAR
			categoryName	= EVAL ~%myCategoryName%~
		RET
			myTypeNumber = typeNumber
	END
BUT_ONLY

PRINT ~myTypeNumber:%myTypeNumber%~
```
🧭 [Use this link](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/IdsHandling/ReadItemcategoryIdFromIdsPatch/setup-IdsHandling.tp2) for a complete code example.
