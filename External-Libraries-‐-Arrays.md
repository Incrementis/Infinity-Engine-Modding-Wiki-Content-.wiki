# Pseudo Dynamic Arrays
📚 The library can be [found here.](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/tree/main/misc/Libraries/dynArrayFunctionalities)

The tests were done with WeiDU v249 64-bit. There is no guarantee that the library works on a WeiDU 32-bit version.

This library offers the possibility to create arrays whose elements can be overwritten without the need to create the same array again. It allows access and change of the elements in an array both inside and outside patching

It is available for the following operating systems:
* [Windows (`tested`)](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/tree/main/misc/Libraries/dynArrayFunctionalities/windows%20version(tested))
* [Mac OS (`not tested`)](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/tree/main/misc/Libraries/dynArrayFunctionalities/mac%20version(not%20tested))
* [Linux (`not tested`)](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/tree/main/misc/Libraries/dynArrayFunctionalities/linux%20version(not%20tested))

The reason for this is that an operating system-specific [WeiDU constant](https://weidu.org/~thebigg/README-WeiDU.html#constant) is used to write to files.

**WNL** `"\r\n"`  Windows new line

**MNL** `"\r"`  (pre-OSX) Macintosh new line

**LNL** `"\n"`  Linux/Unix/OSX new line

Many variables regarding this library have a prefix `!_`, which has three purposes:

1. To identify the variable as a library variable.
2. To decrease the chances of naming conflicts with other variables.
3. To identify that it is a modvariable from mod-dev Incrementis.

⚠️ It is recommended to use the _"~"_ tildes as found in the code examples. Special characters such as _"!"_ must be within tildes.

## DYN_ARRAY_CREATE
**Purpose:**
Creates a dynamic array and patch dynamic array.

The macro saves files in three locations:
* `./weidu_external/workspace/`
* `./weidu_external/%MOD_FOLDER%/temp/arrays/values/`
* `./weidu_external/%MOD_FOLDER%/temp/arrays/`

**Usage:**
Copy these variables to another location and change their values before calling the macro.
This macro can not be used in patching.

```javascript
// Macro variable
OUTER_SET 	~!_slotNumbers~  = 0
OUTER_SPRINT 	~!_setArrayName~ ~!_NULL~
```

**Parameters:**

_!\_slotNumbers_  ➡️ The desired number of elements that the array can hold

_!\_setArrayName_ ➡️ The array name which is needed for further "DYN_ARRAY" function arguments


**Example:**
```javascript
// Variables for the macro variables
OUTER_SET numberOfElements = 1000
OUTER_SPRINT arrayName ~PDA~

// Initilizes macro variables and calls macro DYN_ARRAY_CREATE
OUTER_SET 	~!_slotNumbers~  = ~%numberOfElements%~
OUTER_SPRINT 	~!_setArrayName~ ~%arrayName%~
LAM DYN_ARRAY_CREATE
```
🧭  [Use this link ](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/benchmark/DYNarrays/windows%20version/create1DYNarray/code/arraytest.tp2)for a complete code example.

## DYN_ARRAY_SET_VALUES
**Purpose:**
Replaces/sets values in a dynamic array.
The values ​​can be string or integer values. This allows mixed data types within the array.

**Usage:**
Copy these variables to another location and change their values before calling the macro. It is important to note that this macro has a patch version.


⚠️  `OUTER_SPRINT ~!_arrayValue~ ~!_NULL~` is for strings. If you want to set an integer for an array value, use e.g.  `OUTER_SET ~!_arrayValue~ = 0`

```javascript
// Outer macro variables
OUTER_SET 	~!_position~ =		"-1"
OUTER_SET 	~!_maxSlots~ =		"-1"
OUTER_SET	~!_collected~=		"-1"
OUTER_SPRINT 	~!_useArrayName~ 	~!_NULL~
OUTER_SPRINT 	~!_arrayValue~		~!_NULL~
```

```javascript
// Patch macro variables
SET 	~!_position~ =		"-1"
SET 	~!_maxSlots~ =		"-1"
SET	~!_collected~=		"-1"
SPRINT 	~!_useArrayName~ 	~!_NULL~
SPRINT 	~!_arrayValue~		~!_NULL~
```


**Parameters:**

_!\_position_		➡️ 	The array slot position/index in which the new value will be written

_!\_maxSlots_		➡️ 	The highest value the argument for position/index is allowed to be.
The maximum is in general the max number of elments the array can contain

_!\_collected_		➡️ 	A flag that indicates whether or not the collection process is complete.
0: Collection is in progress.
1: Collection is complete.

_!\_useArrayName_       ➡️ 	The array name in which the array value is written

_!\_arrayValue_	        ➡️ 	The value that is planned to be written to the array.


**Example(outer):**
```javascript
// SET ARRAY VALUES
// ----------------
OUTER_FOR(index = 0; index < numberOfElements; ++index)
BEGIN
        // Initilaizes all macro variables and calls macros DYN_ARRAY_SET_VALUES
	OUTER_SET 	~!_position~ =		index
	OUTER_SET 	~!_maxSlots~ =		numberOfElements
	OUTER_SET	~!_collected~=		0
	OUTER_SPRINT 	~!_useArrayName~ 	~%arrayName%~
	OUTER_SPRINT 	~!_arrayValue~		~!_NULL~
	LAM DYN_ARRAY_SET_VALUES
	
	// All values collected
	ACTION_IF(index = (numberOfElements - 1)) THEN
	BEGIN
                // To be on the safe side, initilaizes all macros variables 
                // and calls macros DYN_ARRAY_SET_VALUES
		OUTER_SET 	~!_position~ =		index
		OUTER_SET 	~!_maxSlots~ =		numberOfElements
		OUTER_SET	~!_collected~=		1
		OUTER_SPRINT 	~!_useArrayName~ 	~%arrayName%~
		OUTER_SPRINT 	~!_arrayValue~		~!_NULL~
		LAM DYN_ARRAY_SET_VALUES
	END
END
```

This also works:
```javascript
// SET ARRAY VALUES
// ----------------
OUTER_FOR(index = 0; index < numberOfElements; ++index)
BEGIN
        // Initilaizes all macros variables and calls macros DYN_ARRAY_SET_VALUES
	OUTER_SET 	~!_position~ =		index
	OUTER_SET 	~!_maxSlots~ =		numberOfElements
	OUTER_SET	~!_collected~=		0
	OUTER_SPRINT 	~!_useArrayName~ 	~%arrayName%~
	OUTER_SPRINT 	~!_arrayValue~		~!_NULL~
	LAM DYN_ARRAY_SET_VALUES
END

// All values collected. To be on the safe side, 
// initilaizes all macro variables 
// and calls macro DYN_ARRAY_SET_VALUES
OUTER_SET 	~!_position~ =		index - 1
OUTER_SET 	~!_maxSlots~ =		numberOfElements
OUTER_SET	~!_collected~=		1
OUTER_SPRINT 	~!_useArrayName~ 	~%arrayName%~
OUTER_SPRINT 	~!_arrayValue~		~!_NULL~
LAM DYN_ARRAY_SET_VALUES
```

🧭 [Use this link ](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/benchmark/DYNarrays/windows%20version/setValues1DYNarray/code/arraytest.tp2)for a complete code example.

**Example(patch):**
```javascript
// Creates a dummy item file
CREATE ~ITM~ ~Testfile~

// Uses the dummy file for patching
COPY_EXISTING ~Testfile.ITM~ ~%MOD_FOLDER%~
// SET ARRAY VALUES
// ----------------
FOR(index = 0; index < numberOfElements; ++index)
BEGIN
        // Initilaizes all macro variables 
        // and calls macro DYN_ARRAY_SET_VALUES
	SET 	~!_position~ =		index
	SET 	~!_maxSlots~ =		numberOfElements
	SET	~!_collected~=		0
	SPRINT 	~!_useArrayName~ 	~%arrayName%~
	SPRINT 	~!_arrayValue~		~!_NULL~
	LPM DYN_ARRAY_SET_VALUES
	
	// All values collected
	PATCH_IF(index = (numberOfElements - 1)) THEN
	BEGIN
                // To be on the safe side, initilaizes all macro variables 
                // and calls macro DYN_ARRAY_SET_VALUES
		SET 	~!_position~ =		index
		SET 	~!_maxSlots~ =		numberOfElements
		SET	~!_collected~=		1
		SPRINT 	~!_useArrayName~ 	~%arrayName%~
		SPRINT 	~!_arrayValue~		~!_NULL~
		LPM DYN_ARRAY_SET_VALUES
	END
END
```

This also works:
```javascript
// Creates a dummy item file
CREATE ~ITM~ ~Testfile~

// Uses the dummy file for patching
COPY_EXISTING ~Testfile.ITM~ ~%MOD_FOLDER%~
// SET ARRAY VALUES
// ----------------
FOR(index = 0; index < numberOfElements; ++index)
BEGIN
        // Initilaizes all macro variables and calls macro DYN_ARRAY_SET_VALUES
	SET 	~!_position~ =		index
	SET 	~!_maxSlots~ =		numberOfElements
	SET	~!_collected~=		0
	SPRINT 	~!_useArrayName~ 	~%arrayName%~
	SPRINT 	~!_arrayValue~		~!_NULL~
	LPM DYN_ARRAY_SET_VALUES
END
// All values collected
// To be on the safe side, initilaizes all macro variables 
// and calls macro DYN_ARRAY_SET_VALUES
SET 	~!_position~ =		index - 1
SET 	~!_maxSlots~ =		numberOfElements
SET	~!_collected~=		1
SPRINT 	~!_useArrayName~ 	~%arrayName%~
SPRINT 	~!_arrayValue~		~!_NULL~
LPM DYN_ARRAY_SET_VALUES
```

🧭 [Use this link ](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/benchmark/DYNarrays/windows%20version/setValues1DYNarrayPatch/code/arraytest.tp2)for a complete code example.


## Get an array value
WeiDU already offers easy array access.

**Example for a simple call:**

⚠️ Be sure to use the correct data type when writing an array value to a variable.
```javascript
// Access to array outside of patching
OUTER_SPRINT arrayName ~PDA~

OUTER_SPRINT test0 $~%arrayName%~(0)
PRINT ~%test0%~
```
```javascript
// Access to array inside of patching
SPRINT arrayName ~PDA~

SPRINT test0 $~%arrayName%~(0)
PATCH_PRINT ~%test0%~
```


**Example of a loop call:**
```javascript
OUTER_SPRINT arrayName ~PDA~

// Looping through an array outside of patching
OUTER_FOR(index = 0; index < numberOfElements; ++index) 
BEGIN
	OUTER_TEXT_SPRINT test0 $~%arrayName%~(~%index%~)
	PRINT ~%test0%~
END
```
🧭 [Use this link ](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/benchmark/DYNarrays/windows%20version/setValues1DYNarray/code/arraytest.tp2)for a complete code example.

```javascript
SPRINT arrayName ~PDA~

// Looping through an array inside of patching
FOR(index = 0; index < numberOfElements; ++index) 
BEGIN
	TEXT_SPRINT test0 $~%arrayName%~(~%index%~)
	PRINT ~%test0%~
END
```
🧭 [Use this link ](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/benchmark/DYNarrays/windows%20version/setValues1DYNarrayPatch/code/arraytest.tp2)for a complete code example.


## Set array value without DYN_ARRAY_SET_VALUES 

While **DYN_ARRAY_SET_VALUES** is primarily used to set values ​​within a loop, it is also possible to modify a specific array element by directly accessing it (i.e. setting values ​​without the need for **DYN_ARRAY_SET_VALUES**).

This type of access is allowed inside and outside of patching.

The setting is also done via a macro, e.g. something like this(A complete working code example can be found at the end of this section):

```javascript
OUTER_SPRINT PDA1 ~Hello World!~
LAM ~!_PDA~
```
**OUTER_SPRINT PDA1** is an array slot variable. It works like this: **<string/integer>\<array name>\<position>**. 

In this case, we write a string value to the second array slot. The first position starts at 0, making 1 the second position.

This specific macros in the code snippet is called outside of patching using **LAM**. 
**LPM** is used for calling a macros inside patching. This call is needed to write into the array.

In general, the macro call looks like this to write to an array: **LAM/LPM ~!_\<array name>\~**.

⚠️ All in all, it has the disadvantage that all values ​​have to be set manually, which means something like this won't work:
```javascript
// Variables
OUTER_SPRINT arrayName ~PDA~
OUTER_SET index = 10
// Abstract setting and call won't work!
OUTER_SPRINT PDA~%index%~ ~Hello World!~
LAM ~!_%arrayName%~
```

Here is a complete functional code example that can be copied and pasted into an empty .tp2 file:

```javascript
BACKUP ~./backup~
AUTHOR ~YOU~
VERSION ~v0.0.0~
// --------------
// Initialization
// --------------
ALWAYS 
	// LIBRARY INCLUDES(Don't change these)
	// ------------------------------------
	INCLUDE ~%MOD_FOLDER%/lib/dynArrayFunctionalities.tph~
	
	// CREATING ITEM FILE(for testing patch version)
	// ----------------------------------------------
	CREATE ~ITM~ ~Testfile~
	
END// End of "ALWAYS"


BEGIN ~Pseudo-Dynamic-Array-Benchmark~

// INIT VARIABLES
// --------------
OUTER_SET numberOfElements = 1000
OUTER_SPRINT arrayName ~PDA~


// CREATE ARRAY
// ------------
ACTION_TIME ~Pseudo-Dynamic-Array-Benchmark~ 
BEGIN
	OUTER_SET 	~!_slotNumbers~  = ~%numberOfElements%~
	OUTER_SPRINT 	~!_setArrayName~ ~%arrayName%~
	LAM DYN_ARRAY_CREATE
END


// ACCESSING ARRAY(Outside of patching)
// ------------------------------------
OUTER_SPRINT PDA1 ~Hello World!~
LAM ~!_PDA~

OUTER_SPRINT test1 $~%arrayName%~(1)
PRINT ~OUTER-STRING: %test1%~


// ACCESSING SAME ARRAY(Inside of patching)
//-----------------------------------------
COPY_EXISTING ~Testfile.ITM~ ~%MOD_FOLDER%~
// ---PRINT
SPRINT test1 $~%arrayName%~(1)
PATCH_PRINT ~PATCH-STRING: %test1%~

// Integer value
SET PDA2 = 42
LPM ~!_PDA~

// ---PRINT
SPRINT test2 $~%arrayName%~(2)
PATCH_PRINT ~PATCH_INTEGER: %test2%~


// What happens if we try to access a value that is not set?
OUTER_SPRINT test3 $~%arrayName%~(0)
// It will print a string. In this case: "PATCH_STRING: %PDA0%"
PRINT ~PATCH_STRING: %test3%~ 

```



## DYN_ARRAY_CLEANUP
**Purpose:** 
Deletes all created dynamic array files for patch and outer version.

**Usage:**
Copy the variable 1 to 1 to somewhere else where you need it 
and change its value before calling macro!
This macro can not be used in patching.
```javascript
// Macros variable
OUTER_SPRINT ~!_deleteArray~ ~!_NULL~
```

**Parameters:**

_!\_deleteArray_ ➡️  The array name for which the files will be deleted

**Example:**
```javascript
// Variable contains a random array name
OUTER_SPRINT arrayName ~PDA~

// Initializes macro variable and calls macro DYN_ARRAY_CLEANUP
OUTER_SPRINT ~!_deleteArray~ ~%arrayName%~
LAM DYN_ARRAY_CLEANUP
```

🧭 [Use this link ](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/benchmark/DYNarrays/windows%20version/cleanup1DYNarray/code/arraytest.tp2)for a complete code example.

## Rudimentary Benchmark
Only the library version [**AUTO_EVAL_STRINGS**](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/tree/main/misc/Libraries/dynArrayFunctionalities/windows%20version(tested)/AUTO_EVAL_STRINGS(outdated)) was tested, but there is a high probability that the results are also valid for the [standard version](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/tree/main/misc/Libraries/dynArrayFunctionalities).

💀 DO **NOT** USE THE [**AUTO_EVAL_STRINGS**](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/tree/main/misc/Libraries/dynArrayFunctionalities/windows%20version(tested)/AUTO_EVAL_STRINGS(outdated)) library version!

💀 DO **NOT** USE THE [**OUTDATED BENCHMARK**](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/tree/main/misc/Libraries/benchmark/DYNarrays/windows%20version/create1DYNarray(outdated)/code) library version!

The results only serve as a superficial guide as to what number of array elements is recommended.
### System Specs

* **WeiDU:** Version 24900
* **Operating System:** Microsoft Windows 11 Home
* **Systemmanufacturer:** Acer
* **Processor:** 12th Gen Intel(R) Core(TM) i7-12700F, 2100 MHz, 12 Cores, 12 logical processors
* **RAM:** 16,0 GB

### DYN_ARRAY_CREATE(outer version)
**.DEBUG** is the file that WeiDU generates for each mod. When **ACTION_TIME** is used, WeiDU writes the specific process (chain of processes) to the **\<Modname\>.DEBUG** file.

📓  The "_Time Stopwatch_" column is relevant because it indicates the time actually needed for processing.

|Time Stopwatch  | Number of Entries|Time .DEBUG |
|----------------|------------------|-------------
|0.00 sec        |1,000             |~0.016 sec~   |
|0.22 sec        |2,000             |~0.047 sec~   |
|0.35 sec        |3,000             |~0.031 sec~   |
|1.26 sec        |10,000            |NO DATA     |
|4.02 sec        |20,000            |~1.203 sec~   |
|8.53 sec        |30,000            |~5.391 sec~   |
|15.28 sec       |40,000            |~8.672 sec~   |
|22.43 sec       |50,000            |~11.641 sec~  |
|34.59 sec       |60,000            |~16.750 sec~  |
|45.69 sec       |70,000            |~20.234 sec~  |
|2 min 40 sec    |140,000           |~80.984 sec~  |


### DYN_ARRAY_SET_VALUES(outer version)
This table is the result of creating a pseudodynamic array using **DYN_ARRAY_CREATE** and filling it with values ​​using **DYN_ARRAY_SET_VALUES**.

📓  The "_Time Stopwatch_" column is relevant because it indicates the time actually needed for processing.

|Time Stopwatch  | Number of Entries|Time .DEBUG |Recommended  |
|----------------|------------------|------------|-------------|
|0.21 sec        |1,000             |~0.000 sec~   |ok           |
|0.24 sec        |2,000             |~0.016 sec~   |ok           |
|0.34 sec        |3,000             |~0.219 sec~   |ok           |
|4.53 sec        |10,000            |~2.266 sec~   |ok           |
|16.32 sec       |20,000            |~6.438 sec~   |ok(depends)  |
|37.75 sec       |30,000            |~15.875 sec~  |critical     |
|1 min 05.8 sec  |40,000            |~26.563 sec~  |not ok       |
|1 min 37.76 sec |50,000            | NO DATA    |not ok       |
|2 min 19.49 sec |60,000            |~57.172 sec~  |not ok       |
|3 min 03.00 sec |70,000            |~79.094 sec~  |not ok       |
|11 min 38.26 sec|140,000           |~321.875 sec~ |not ok       |

<br>

🐌 _**NOTE:**_

There is a big time difference between **DYN_ARRAY_CREATE** and **DYN_ARRAY_SET_VALUES**. The time **DYN_ARRAY_CREATE** subtracted from the time of **DYN_ARRAY_SET_VALUES** gives the process time for **DYN_ARRAY_SET_VALUES**. 

### DYN_ARRAY_SET_VALUES(patch version)
This table is the result of creating a pseudodynamic array using **DYN_ARRAY_CREATE** and filling it with values ​​using **DYN_ARRAY_SET_VALUES**.

📓  The "_Time Stopwatch_" column is relevant because it indicates the time actually needed for processing.

|Time Stopwatch  | Number of Entries|Time .DEBUG |Recommended  |
|----------------|------------------|------------|-------------|
|0.25 sec        |1,000             |~0.016 sec~   |ok           |
|0.54 sec        |2,000             |~0.047 sec~   |ok           |
|0.60 sec        |3,000             |~0.219 sec~   |ok           |
|4.14 sec        |10,000            |~1.406 sec~   |ok           |
|14.68 sec       |20,000            |~6.250 sec~   |ok(depends)  |
|34.88 sec       |30,000            |~15.391 sec~  |critical     |
|59.35 sec       |40,000            |~27.344 sec~  |not ok       |
|1 min 32.23 sec |50,000            |~32.703 sec~  |not ok       |
|2 min 07.64 sec |60,000            |~56.188 sec~  |not ok       |
|2 min 55.87 sec |70,000            |~69.438 sec~  |not ok       |
|11 min 26.69 sec|140,000           |~316.078 sec~ |not ok       |

<br>

🐌 _**NOTE:**_

There is a big time difference between **DYN_ARRAY_CREATE** and **DYN_ARRAY_SET_VALUES**. The time **DYN_ARRAY_CREATE** subtracted from the time of **DYN_ARRAY_SET_VALUES** gives the process time for **DYN_ARRAY_SET_VALUES**. 
