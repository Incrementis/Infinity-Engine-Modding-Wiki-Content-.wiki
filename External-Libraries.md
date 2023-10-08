# External libraries for WeiDU Mods

TODO: Check if header can be structured differently as the font sizes are not "good"!

## Error

## Warning

## Items

## Arrays
### Pseudo Dynamic Arrays(dynArrayFunctionalities.tph -> TODO: Link to library)
This library offers the possibility to create arrays whose elements can be overwritten without the need to create the same array again. It allows access and change of the elements in an array both inside and outside patching

It is available for the following operating systems:
* Windows (`tested`)
* Mac OS (`not tested`)
* Liunx (`not tested`)

The reason for this is that an operating system-specific [WeiDU constant](https://weidu.org/~thebigg/README-WeiDU.html#constant) is used to write to files.

**WNL** `"\r\n"`  Windows new line

**MNL** `"\r"`  (pre-OSX) Macintosh new line

**LNL** `"\n"`  Linux/Unix/OSX new line

Most variables regarding this library have a prefix `!_`, which has three purposes:

1. To identify the variable as a library variable.
2. To decrease the chances of naming conflicts with other variables.
3. To identify that it is a modvariable from mod-dev Incrementis.


#### DYN_ARRAY_CREATE
**Purpose:**
Creates a dynamic array and patch dynamic array

**Usage:**
Copy these variables to another location and change their values before calling the macro.
This macro can not be used in patching.

**Parameters:**

_!\_slotNumbers_  ->The desired number of elements that the array can hold

_!\_setArrayName_ ->The array name which is needed for further "DYN_ARRAY" function arguments

```javascript
// Macros variable
OUTER_SET 	~!_slotNumbers~  = 0
OUTER_SPRINT 	~!_setArrayName~ ~!_NULL~
```


**Example:**
```javascript
// Variables for the macros variables
OUTER_SET numberOfElements = 1000
OUTER_SPRINT arrayName ~PDA~

// Initilizes macros variables calls macros DYN_ARRAY_CREATE
OUTER_SET 	~!_slotNumbers~  = ~%numberOfElements%~
OUTER_SPRINT 	~!_setArrayName~ ~%arrayName%~
LAM DYN_ARRAY_CREATE
```
TODO: Link to a codefile

#### Set(?!)
#### Get(?!)
#### DYN_ARRAY_CLEANUP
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

_!\_deleteArray_ -> The array name for which the files will be deleted

**Example:**
```javascript
// Variable contains a random array name
OUTER_SPRINT arrayName ~PDA~

// Calls macros DYN_ARRAY_CLEANUP
OUTER_SPRINT ~!_deleteArray~ ~%arrayName%~
LAM DYN_ARRAY_CLEANUP
```

TODO: Link to a codefile

#### Cleanup(?!)
#### Rudimentary Benchmark
Only the library version **AUTO_EVAL_STRINGS** was tested, but there is a high probability that the results are also valid for the standard version.

TODO: link to the library and point out that this version is not needed anymore as the default version also works with AUTO_EVAL_STRINGS 

The results only serve as a superficial guide as to what number of array elements is recommended.
##### System Specs

* **WeiDU:** Version 24900
* **Operating System:** Microsoft Windows 11 Home
* **Systemmanufacturer:** Acer
* **Processor:** 12th Gen Intel(R) Core(TM) i7-12700F, 2100 MHz, 12 Cores, 12 logical processors
* **RAM:** 16,0 GB

##### DYN_ARRAY_CREATE(outer version)
**.DEBUG** is the file that WeiDU generates for each mod. When **ACTION_TIME** is used, WeiDU writes the specific process (chain of processes) to the **\<Modname\>.DEBUG** file.

|Time Stopwatch  | Number of Entries|Time .DEBUG |
|----------------|------------------|-------------
|0.00 sec        |1,000             |0.016 sec   |
|0.22 sec        |2,000             |0.047 sec   |
|0.35 sec        |3,000             |0.031 sec   |
|1.26 sec        |10,000            |NO DATA     |
|4.02 sec        |20,000            |1.203 sec   |
|8.53 sec        |30,000            |5.391 sec   |
|15.28 sec       |40,000            |8.672 sec   |
|22.43 sec       |50,000            |11.641 sec  |
|34.59 sec       |60,000            |16.750 sec  |
|45.69 sec       |70,000            |20.234 sec  |
|2 min 40 sec    |140,000           |80.984 sec  |


##### DYN_ARRAY_SET_VALUES(outer version)
This table is the result of creating a pseudodynamic array using **DYN_ARRAY_CREATE** and filling it with values ​​using **DYN_ARRAY_SET_VALUES**.

|Time Stopwatch  | Number of Entries|Time .DEBUG |Recommended  |
|----------------|------------------|------------|-------------|
|0.21 sec        |1,000             |0.000 sec   |ok           |
|0.24 sec        |2,000             |0.016 sec   |ok           |
|0.34 sec        |3,000             |0.219 sec   |ok           |
|4.53 sec        |10,000            |2.266 sec   |ok           |
|16.32 sec       |20,000            |6.438 sec   |ok(depends)  |
|37.75 sec       |30,000            |15.875 sec  |critical     |
|1 min 05.8 sec  |40,000            |26.563 sec  |not ok       |
|1 min 37.76 sec |50,000            | NO DATA    |not ok       |
|2 min 19.49 sec |60,000            |57.172 sec  |not ok       |
|3 min 03.00 sec |70,000            |79.094 sec  |not ok       |
|11 min 38.26 sec|140,000           |321.875 sec |not ok       |

<br>

_**NOTE:**_

There is a big time difference between **DYN_ARRAY_CREATE** and **DYN_ARRAY_SET_VALUES**. The time **DYN_ARRAY_CREATE** subtracted from the time of **DYN_ARRAY_SET_VALUES** gives the process time for **DYN_ARRAY_SET_VALUES**. 

##### DYN_ARRAY_SET_VALUES(patch version)
This table is the result of creating a pseudodynamic array using **DYN_ARRAY_CREATE** and filling it with values ​​using **DYN_ARRAY_SET_VALUES**.

|Time Stopwatch  | Number of Entries|Time .DEBUG |Recommended  |
|----------------|------------------|------------|-------------|
|0.25 sec        |1,000             |0.016 sec   |ok           |
|0.54 sec        |2,000             |0.047 sec   |ok           |
|0.60 sec        |3,000             |0.219 sec   |ok           |
|4.14 sec        |10,000            |1.406 sec   |ok           |
|14.68 sec       |20,000            |6.250 sec   |ok(depends)  |
|34.88 sec       |30,000            |15.391 sec  |critical     |
|59.35 sec       |40,000            |27.344 sec  |not ok       |
|1 min 32.23 sec |50,000            |32.703 sec  |not ok       |
|2 min 07.64 sec |60,000            |56.188 sec  |not ok       |
|2 min 55.87 sec |70,000            |69.438 sec  |not ok       |
|11 min 26.69 sec|140,000           |316.078 sec |not ok       |

<br>

_**NOTE:**_

There is a big time difference between **DYN_ARRAY_CREATE** and **DYN_ARRAY_SET_VALUES**. The time **DYN_ARRAY_CREATE** subtracted from the time of **DYN_ARRAY_SET_VALUES** gives the process time for **DYN_ARRAY_SET_VALUES**. 

##### Explanation of the results
NOTE: No need to go thorugh WeiDU source code. Personal thoughts are enough!

## Game files(?!)
### dialog.tlk(?!)