# UIHandling

📚 The library **UIHandling.tph** can be [found here.](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/tree/main/misc/Libraries)

The tests were done with WeiDU v249 64-bit. There is no guarantee that the library works on a WeiDU 32-bit version.

This library is designed to handle specific UI manipulations. It has the potential to grow as my personal demand for more features increases.

The library has been **tested on Windows 11** and is likely to work on other operating systems, such as Linux and macOS. It may also work on older versions of Windows.


## IWDEE_SEQUENCE_TEXTPOS_AND_TITLE
Since it's a dimorphic function, it can be used for outer and patching files.
To call this function outside of patching, use the keyword `LAF`. To call it inside patching, use the keyword `LPF`.

The function creates the following files:
* `./weidu_external/workspace/data/temp/M_!_sqfn_!_7d6ded.dat` - This file will be deleted during installation
* `./weidu_external/workspace/M_!_init.lua` - This file is copied to the override folder
* `./weidu_external/workspace/M_!_sqfn.lua` - This file is copied to the override folder
* `./weidu_external/workspace/data/!_uiMenu_!_700d99.dat` - This file will be deleted during installation

**Purpose:**
Customizes [`TextScreen(S:TextList*)`](https://gibberlings3.github.io/iesdp/scripting/actions/bg2actions.htm#199) sequences in **IWDEE** by setting titles and textarea positions.
Specifically targets IWDEE's **UI.MENU**, adding **SHA-256 markers** for unique identification.
Overwrites the `name 'CHAPTER'` menu, potentially conflicting with other mods.
Also addresses the issue where `TextScreen(S:TextList*)` [sequences inherit the last sequence's title](https://github.com/Incrementis/Tutorils-Historical-Encyclopedias-/issues/18#issuecomment-2632447772).

If you have difficulty understanding the context of the function in general, please check [Chapter Text Screen Tutorial](http://www.shsforums.net/topic/28109-chapter-text-screen-tutorial/). Except for other EE games like BGEE, SoD and BG2EE, IWDEE has titles for its sequences.

**Parameters:**

_arrayName_ ➡️           Array containing sequence information. Each element should be formatted as:
<br>
`~\<title> <strref of text> <x-coordinate> <y-coordinate> <textarea width> <textarea height>\~`
<br>
The title must not contain any spaces.
<br>
Example: `~Fighter 44 700 218 156 161~`.
Refer to [ACTION_DEFINE_ARRAY in WeiDU](https://weidu.org/~thebigg/README-WeiDU.html#ACTION_DEFINE_ARRAY) for array details.

_deactivateChecks_ ➡️ The default is 0 for not disabled and 1 for disabled. 
Disabling improves slightly performance but increases the risk of duplicates (title and strref).

### Example: Outer
```js
// Inputarray: 
// ~<title> <strref of text> <x-coordinate> <y-coordinate> <textarea width> <textarea height>~
ACTION_DEFINE_ARRAY testArray1
BEGIN
	~Fighter 	44 	700 218 156 161~
	~Thief 		45 	600 217 146 151~
	~Cleric 	792 	500 216 136 141~
	~Paladin 	2589 	400 215 126 131~
	~Wizard 	48 	300 214 116 121~
END

// Function call with default value deactivateChecks=0.
LAF IWDEE_SEQUENCE_TEXTPOS_AND_TITLE 
	STR_VAR
		arrayName = "testArray1"
END

```
🧭 [Use this link](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/UIHandling/IwdeeSequenceTextposAndTitleOuter/setup-uiManipulation.tp2) for a complete code example.

🧭 [Use this link](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/tree/main/misc/Libraries/testcode/UIHandling/IwdeeSequenceTextposAndTitleOuter/2da) for a complete 2da example. (If there are visible lines between and before headings 0 and 1, they are generally spaces or tabs. I don't know why GitHub displays it this way.)

### Example: Patch
```javascript
COPY_EXISTING ~Testfile.ITM~ ~%MOD_FOLDER%~
	// Inputarray: 
	// ~<title> <strref of text> <x-coordinate> <y-coordinate> <textarea width> <textarea height>~
	PATCH_DEFINE_ARRAY testArray1
	BEGIN
		~Fighter 	44 	700 218 156 161~
		~Thief 		45 	600 217 146 151~
		~Cleric 	792 	500 216 136 141~
		~Paladin 	2589 	400 215 126 131~
		~Wizard 	48 	300 214 116 121~
	END

	// Function call with default value deactivateChecks=0.
	LPF IWDEE_SEQUENCE_TEXTPOS_AND_TITLE 
		STR_VAR
			arrayName = "testArray1"
	END
```
🧭 [Use this link](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/UIHandling/IwdeeSequenceTextposAndTitlePatch/setup-uiManipulation.tp2) for a complete code example.

🧭 [Use this link](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/tree/main/misc/Libraries/testcode/UIHandling/IwdeeSequenceTextposAndTitlePatch/2da) for a complete 2da example.(If there are visible lines between and before headings 0 and 1, they are generally spaces or tabs. I don't know why GitHub displays it this way.)

### M_!_init.lua
["Drop any .lua file with a prefix of M_ into override, and the engine will load it just like BGEE.lua."](https://forums.beamdog.com/discussion/57210/m-lua-files-and-bgee-lua). 
<br>
**M_!_init.lua** is generally used to initialize Lua variables.
The prefix "bang_*" symbolizes my mod-dev prefix "!_".
* "_bang_sequenceTitles_" is an array containing the title of the sequence.
* "_bang_sequenceScrollText_" is an array containing the strrefs of the texts for the specific sequence being displayed.

```lua
bang_sequenceTitles = {}
bang_sequenceTitles[0] = "Fighter" 
bang_sequenceTitles[1] = "Thief" 
bang_sequenceTitles[2] = "Cleric" 
bang_sequenceTitles[3] = "Paladin" 
bang_sequenceTitles[4] = "Wizard"
--(SHA-256):!_c6f50d
bang_sequenceScrollText = {}
--(SHA-256):!_4464af
```
The code snippet shows what it might look like when using the input array in the [code examples above](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/wiki/External-Libraries-%E2%80%90-UI-Handling#example-outer).

The SHA-256 numbers are used as unique markers, eliminating the need for complicated and risky regular expressions.
A list of the all used SHA-256 markers can be found [here](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/tree/main/misc/SHA-256%20Markers). 
<br>
it is structured as follows: `!_<first six digits of the generated number>`
<br>
For more information, see the comment in the code line `<<<<<<<<./weidu_external/workspace/data/!_uiMenu_!_700d99.dat`.


### M_!_sqfn.lua
["Drop any .lua file with a prefix of M_ into override, and the engine will load it just like BGEE.lua."](https://forums.beamdog.com/discussion/57210/m-lua-files-and-bgee-lua). 
<br>
**M_!_sqfn.lua** is generally used to initialize Lua sequence functions.
The prefix "bang_*" symbolizes my mod-dev prefix "!_".

```lua
--Purpose: Retrieves sequence title for TextScreen(S:TextList*).
function bang_getSequenceTitle()
	local text = 0
	for text=0,#bang_sequenceScrollText,1
	do
		if(bang_sequenceScrollText[text] == text_CHAPTERSCROLL) then
			text_CHAPTERSCROLL_title = bang_sequenceTitles[text]
			return text_CHAPTERSCROLL_title
		end
	end
end--(SHA-256):!_8719de


--Purpose: Dynamically sets sequence text position.
function bang_setSequenceTextPosition()
	bang_sequenceScrollText[0] = Infinity_FetchString(44) 
	if(text_CHAPTERSCROLL == bang_sequenceScrollText[0]) then 
		Infinity_SetArea('text_CHAPTERSCROLL_item', 700, 218, 156, 161) 
	end
	bang_sequenceScrollText[1] = Infinity_FetchString(45) 
	if(text_CHAPTERSCROLL == bang_sequenceScrollText[1]) then 
		Infinity_SetArea('text_CHAPTERSCROLL_item', 600, 217, 146, 151) 
	end
	bang_sequenceScrollText[2] = Infinity_FetchString(792) 
	if(text_CHAPTERSCROLL == bang_sequenceScrollText[2]) then 
		Infinity_SetArea('text_CHAPTERSCROLL_item', 500, 216, 136, 141) 
	end
	bang_sequenceScrollText[3] = Infinity_FetchString(2589) 
	if(text_CHAPTERSCROLL == bang_sequenceScrollText[3]) then 
		Infinity_SetArea('text_CHAPTERSCROLL_item', 400, 215, 126, 131) 
	end
	bang_sequenceScrollText[4] = Infinity_FetchString(48) 
	if(text_CHAPTERSCROLL == bang_sequenceScrollText[4]) then 
		Infinity_SetArea('text_CHAPTERSCROLL_item', 300, 214, 116, 121) 
	end
end--(SHA-256):!_7d6ded
```
The code snippet shows what it might look like when using the input array in the [code examples above](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/wiki/External-Libraries-%E2%80%90-UI-Handling#example-outer).

The SHA-256 numbers are used as unique markers, eliminating the need for complicated and risky regular expressions.
A list of the all used SHA-256 markers can be found [here](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/tree/main/misc/SHA-256%20Markers). 
<br>
it is structured as follows: `!_<first six digits of the generated number>`
<br>
For more information, see the comment in the code line `<<<<<<<<./weidu_external/workspace/data/!_uiMenu_!_700d99.dat`.

### Rudimentary Benchmark

📓  The "_Time Stopwatch_" column is relevant because it indicates the time actually needed for processing.
<br>
The WeiDU DEBUG files containing the time can be found [here](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/tree/main/misc/Libraries/benchmark/UIHandling/IWDEE_SEQUENCE_TEXTPOS_AND_TITLE), but do not seem to be accurate regarding longer process times, as they (incorrectly) show a lower time taken.

💀 DO **NOT** USE THE [**OUTDATED BENCHMARK**](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/tree/main/misc/Libraries/benchmark/UIHandling/IWDEE_SEQUENCE_TEXTPOS_AND_TITLE(outdated)/code) library version!

The results only serve as a superficial guide as to what number of array elements is recommended.
### System Specs

* **WeiDU:** Version 24900
* **Operating System:** Microsoft Windows 11 Home
* **Systemmanufacturer:** Acer
* **Processor:** 12th Gen Intel(R) Core(TM) i7-12700F, 2100 MHz, 12 Cores, 12 logical processors
* **RAM:** 80 GB

#### Time Stopwatch

|Activated Sanity Checks    | Number of Entries |Deactivated  Sanity Checks| 
|---------------------------|-------------------|--------------------------|
|0.00 sec                   |10                 |0.00 sec                  |
|0.00 sec                   |100                |0.00 sec                  |
|1.00 sec                   |1k                 |0.50 sec                  |
|1.90 sec                   |2k                 |1.45 sec                  |
|5.50 sec                   |3k                 |4.90 sec                  |
|9.38 sec                   |4k                 |8.40 sec                  |
|13.92 sec                  |5k                 |12.50 sec                 |
|20.00 sec                  |6k                 |18.00 sec                 |
|26.30 sec                  |7k                 |24.50 sec                 |
|34.30 sec                  |8k                 |31.00 sec                 |
|42.80 sec                  |9k                 |42.00 sec                 |
|51.44 sec                  |10k                |48.40 sec                 |
|2min 11.80 sec             |20k                |2min 9.00 sec             |
|5min 12.00 sec             |30k                |5min 15.00 sec            |

Comparing the two options "_Deactivated Sanity Checks_" and "_Activated Sanity Checks_", there is no reason to disable the sanity checks. The `deactivateChecks` parameter remains, as the option to reactivate the commented-out code responsible for duplicate checking in the input array is retained. Be warned, This significantly decreases performance if reactivated.
<br>
It is recommended to perform such sanity checks directly on the input array before installation using Excel or LibreOffice Calc.

🚨 **Although the time required for the few entries shown in the table seems high, it still seems acceptable**. 
<br>
This is because a use case requiring more than 10,000 sequences (e.g., chapter, dream, or other sequences) is unlikely. The memory required for, say, 30,000 sequences would likely be at least 18 GB of RAM hard disk space, assuming we use 600 KB for a background image (see the size of the compressed file GUICHP6B.MOS). This does not include possible additional files such as sound files or 2DA files.

