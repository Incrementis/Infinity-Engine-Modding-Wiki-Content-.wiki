# External libraries for WeiDU Mods

TODO: Check if header can be structured differently as the font sizes are not "good"!

## Error

## Warning

## Items

## Arrays(?!)
### Pseudo Dynamic Arrays(?!)
#### Create(?!)
#### Set(?!)
#### Get(?!)
#### Cleanup(?!)
#### Rudimentary Benchmark(?!)

##### System Specs

* **WeiDU:** Version 24900
* **Operating System:** Microsoft Windows 11 Home
* **Systemname:**  7CORE
* **Systemmanufacturer:** Acer
* **Processor:** 12th Gen Intel(R) Core(TM) i7-12700F, 2100 MHz, 12 Cores, 12 logical processors
* **RAM:** 16,0 GB

##### DYN_ARRAY_CREATE
|Time stopwatch  | Number of Entries|Time .DEBUG |
|----------------|------------------|-------------
|0.00 sec        |1,000             |0.016 sec   |
|0.22 sec        |2,000             |0.047 sec   |
|0.35 sec        |3,000             |0.031 sec   |
|1.26 sec        |10,000            |No Data     |
|4.02 sec        |20,000            |1.203 sec   |
|8.53 sec        |30,000            |5.391 sec   |
|15.28 sec       |40,000            |8.672 sec   |
|22.43 sec       |50,000            |11.641 sec  |
|34.59 sec       |60,000            |16.750 sec  |
|45.69 sec       |70,000            |20.234 sec  |
|2 min 40 sec    |140,000           |80.984 sec  |



The following results are outdated but may be historically relevant(This table may eventually be deleted).

|Time stopwatch  | Number of Entries|Time .DEBUG |
|----------------|------------------|-------------
|5.64 sec        |1,000             |0.078 sec|
|11.30 sec       |2,000             |0.172 sec|
|16.85 sec       |3,000             |0.250 sec|
|22.74 sec       |4,000             |0.703 sec|
|29.94 sec       |5,000             |0.766 sec|
|36.42 sec       |6,000             |0.938 sec|
|43.30 sec       |7,000             |1.969 sec|
|52.25 sec       |8,000             |1.438 sec|
|58.36 sec       |9,000             |2.766 sec|
|1 min 8.07 sec  |10,000            |3.688 sec|
|3 min 12.32 sec |20,000            |16.016 sec|

The code in **DYN_ARRAY_CREATE** that produced the results is:
```javascript	
// Includes array element slots as variables into the array (The tab space is for formatting)
OUTER_FOR(index = 0; index < ~!_slotNumbers~; ++index) BEGIN		
	APPEND_OUTER ~./weidu_external/temp/arrays/!_%!_setArrayName%.tpa~ ~~~~~	"%%!_setArrayName%%index%%"~~~~~
	APPEND_OUTER ~./weidu_external/temp/arrays/!_patch%!_setArrayName%.tpa~ ~~~~~	"%%!_setArrayName%%index%%"~~~~~
END
```

##### Explanation of the results
NOTE: No need to go thorugh WeiDU source code. Personal thoughts are enough!

## Game files(?!)
### dialog.tlk(?!)