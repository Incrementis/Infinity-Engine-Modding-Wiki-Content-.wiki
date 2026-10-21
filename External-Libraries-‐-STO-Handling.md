# StoHandling

📚 The library **StoHandling.tph** can be [found here.](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/tree/main/misc/Libraries)

The tests were done with WeiDU v249 64-bit. There is no guarantee that the library works on a WeiDU 32-bit version.

This library is designed to handle specific STO type of files. It has the potential to grow as my personal demand for more features increases.

The library has been **tested on Windows 11** and is likely to work on other operating systems, such as Linux and macOS. It may also work on older versions of Windows.

## ADD_ITEMTYPES_IN_STO

**Purpose:** 
<br>
Adds a purchasable item type to specified STO files, either by filename or group name.
<br>
Allows for combined selection and inverted selection (exclusion) of STO files.

I use this function in combination with: 

* [ADD_ITEMTYPE_IN_2DA](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/wiki/External-Libraries-%E2%80%90-2DA-Handling#add_itemtype_in_2da) creates a new itemtype/category.
* [ADD_ITEMCATEGORY_IN_IDS](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/wiki/External-Libraries-%E2%80%90-IDS-Handling#add_itemcategory_in_ids) adds into the specific IDS so that the itemtype is open for further internal use.
* [READ_ITEMCATEGORY_ID_FROM_IDS](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/wiki/External-Libraries-%E2%80%90-IDS-Handling#read_itemcategory_id_from_ids) is optional because the item type can be retrieved from ADD_ITEMTYPE_IN_2DA, too.

**Parameters:**

_itemtype_ ➡️The item type (category) as an integer value, used as a purchasable item type in STO.

_invertSelection_ ➡️If set to 1, inverts the selection of STO files in groupStoArray and singleStoArray,
                   adding the item type to all STOs EXCEPT those specified in the arrays.

_groupStoArray_ ➡️An array of STO names (not filenames, but strrefs), used to identify groups of STO files.

_singleStoArray_ ➡️An array of STO filenames (resrefs), e.g., "KUOSWALD.sto" (without the ".sto" extension).

### Example 1: Outer
```javascript
// INIT ARRAYS
// -----------
// INIT ARRAYS
// -----------
ACTION_DEFINE_ARRAY StoTestSingleArray
BEGIN
	~EHPOMAB~
	~KUOSWALD~
END

ACTION_DEFINE_ARRAY StoTestGroupArray
BEGIN
	36777//~Gem Bag~(IWDEE)
	10235//~The Evening Shade~(IWDEE)
END

// TEST1: Manipulating group STOs and single STOs
// ---------------------------------------------
LAF ADD_ITEMTYPES_IN_STO
	INT_VAR
		itemtype 	= 75
	STR_VAR
		singleStoArray 	= "StoTestSingleArray"
		groupStoArray 	= "StoTestGroupArray"
END
```


🧭 [Use this link](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/StoHandling/addItemtypesInStoOuter/setup-StoHandling.tp2) for a complete code example.


### Example 2: Patch
```javascript
// PATCHING ITEM TESTFILE
// ----------------------
COPY_EXISTING ~Testfile.ITM~ override

	// INIT ARRAYS
	// -----------
	PATCH_DEFINE_ARRAY StoTestSingleArray
	BEGIN
		~EHPOMAB~
		~KUOSWALD~
	END

	PATCH_DEFINE_ARRAY StoTestGroupArray
	BEGIN
		36777//~Gem Bag~(IWDEE)
		10235//~The Evening Shade~(IWDEE)
	END

	// TEST4: Manipulating group STOs and single STOs(exclusion)
	// ---------------------------------------------------------
	LPF ADD_ITEMTYPES_IN_STO
		INT_VAR
			itemtype 	= 75
			invertSelection = 1
		STR_VAR
			singleStoArray 	= "StoTestSingleArray"
			groupStoArray 	= "StoTestGroupArray"
	END
```

🧭 [Use this link](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/StoHandling/addItemtypesInStoPatch/setup-StoHandling.tp2) for a complete code example.