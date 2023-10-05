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
#### Rudimentary Benchmark
Only the library version **AUTO_EVAL_STRINGS** was tested.
##### System Specs

* **WeiDU:** Version 24900
* **Operating System:** Microsoft Windows 11 Home
* **Systemname:**  7CORE
* **Systemmanufacturer:** Acer
* **Processor:** 12th Gen Intel(R) Core(TM) i7-12700F, 2100 MHz, 12 Cores, 12 logical processors
* **RAM:** 16,0 GB

##### DYN_ARRAY_CREATE(outer version)
**.DEBUG** is the file that WeiDU generates for each mod. When **ACTION_TIME** is used, WeiDU writes the specific process (chain of processes) to the **<Modname>.DEBUG** file.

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
|        |1,000             |   |ok           |
|     |2,000             |   |ok           |
|        |3,000             |  |ok           |
|        |10,000            |   |ok           |
|       |20,000            |   |ok(depends)  |
|       |30,000            |  |critical     |
|  |40,000            |  |not ok       |
| |50,000            |     |not ok       |
| |60,000            |  |not ok       |
| |70,000            | |not ok       |
||140,000           | |not ok       |

<br>

_**NOTE:**_

There is a big time difference between **DYN_ARRAY_CREATE** and **DYN_ARRAY_SET_VALUES**. The time **DYN_ARRAY_CREATE** subtracted from the time of **DYN_ARRAY_SET_VALUES** gives the process time for **DYN_ARRAY_SET_VALUES**. 

##### Explanation of the results
NOTE: No need to go thorugh WeiDU source code. Personal thoughts are enough!

## Game files(?!)
### dialog.tlk(?!)