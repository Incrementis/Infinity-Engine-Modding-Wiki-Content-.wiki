# Errors and Warnings
📚 The libraries **errors.tph** and **warnings.tph** can be [found here.](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/tree/main/misc/Libraries)

Those libraries are designed to handle warnings and errors of different kinds. It has the potential to grow as my personal demand for more features increases.

The libraries have been **tested on Windows 11** and are likely to work on other operating systems, such as Linux and macOS. They may also work on older versions of Windows.

* prefix "**ERR**" in "**ERR_\<function name>**" indicates that this is an error function
* prefix "**WARN**" in "**WARN_\<function name>**" indicates that this is a warning function

## ERR_EVALUATE_FILE_EXISTANCE
Since it's a dimorphic function, it can be used for outer and patching files.
To call this function outside of patching, use the keyword `LAF`. To call it inside patching, use the keyword `LPF`.

**Purpose:** Raises a warning if the specified file exists

**Parameters:**

_file_ 	➡️ The name of the file to check for existence

_message_ ➡️ The error message to display upon file existence

### Example 1: Outer

```javascript
// Creates a file array
ACTION_DEFINE_ARRAY files 
BEGIN 
	~dlc/sod-dlc.zip~ 
	~sod-dlc.zip~ 
END

// OUTSIDE OF PATCHING
// -------------------
OUTER_SPRINT error ~Hello World!~

// Checks all game shortcuts
OUTER_FOR (index = 0; VARIABLE_IS_SET $files(~%index%~); ++index) BEGIN

	// Gets specific file
	OUTER_TEXT_SPRINT file $files(~%index%~)

	// Calls error
	LAF ERR_EVALUATE_FILE_EXISTANCE 
		STR_VAR 
			file 	= EVAL ~%file%~
			message = EVAL ~%error%~
		END
END
```

"**OUTER_SPRINT**" allows the use of _@integer_ values, e.g. `OUTER_SPRINT error @1073741823` which can be used to raise an error in different languages.


### Example 2: Patch

```javascript
// Creates a file array
ACTION_DEFINE_ARRAY files 
BEGIN 
	~dlc/sod-dlc.zip~ 
	~sod-dlc.zip~ 
END

// Creates a dummy item file
CREATE ~ITM~ ~Testfile~

// PATCHING ITEM TESTFILE
// ----------------------
COPY_EXISTING ~Testfile.ITM~ ~%MOD_FOLDER%~
SPRINT error ~Hello World!~

// Checks all files
FOR (index = 0; VARIABLE_IS_SET $files(~%index%~); ++index) BEGIN

	// Gets specific file
	TEXT_SPRINT file $files(~%index%~)

	// Calls error
	LPF ERR_EVALUATE_FILE_EXISTANCE 
		STR_VAR 
			file 	= EVAL ~%file%~
			message = EVAL ~%error%~
		END
END
```

"**SPRINT**" allows the use of _@integer_ values, e.g. `SPRINT error @1073741823` which can be used to raise an error in different languages.


## ERR_EVALUATE_GAME_EXISTANCE
Since it's a dimorphic function, it can be used for outer and patching files.
To call this function outside of patching, use the keyword `LAF`. To call it inside patching, use the keyword `LPF`.

**Purpose:** Raises an error if the specified WeiDU game short is detected and prevents further installation

**Parameters:**

_game_ 	➡️ The WeiDU game short identifier to check for installation

_message_ ➡️ The error message to display if the specified game is detected


### Example 1: Outer
```javascript
// Creates an array with game shortcuts which are incompatible with mod
ACTION_DEFINE_ARRAY games_incompatible
BEGIN 
	~bg2~
 	~tob~
	~iwd2~
	~pst~
	~bg1~
	~totsc~
	~iwd1~
	~how~
	~totlm~
	~tutu~
	~tutu_totsc~
	~bgt~
	~ca~
	~iwd_in_bg2~
	~bgee~
	~bg2ee~
	~eet~
	~iwdee~
	~pstee~ 
END

// OUTSIDE OF PATCHING
// -------------------
OUTER_SPRINT error ~Hello World!~

// Checks all game shortcuts
OUTER_FOR (index = 0; VARIABLE_IS_SET $games_incompatible(~%index%~); ++index) BEGIN

	// Gets specific game shortcut
	OUTER_TEXT_SPRINT game $games_incompatible(~%index%~)

	// Calls error 
	LAF ERR_EVALUATE_GAME_EXISTANCE 
		STR_VAR 
			game 	= EVAL ~%game%~
			message = EVAL ~%error%~
		END
END
```
"**OUTER_SPRINT**" allows the use of _@integer_ values, e.g. `OUTER_SPRINT error @1073741823` which can be used to raise an error in different languages.

🧭 [Use this link](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/errors%20and%20warnings/setup-games_incompatible.tp2) for a complete code example.

### Example 2: Patch

```javascript
// Creates an array with game shortcuts which are incompatible with mod
ACTION_DEFINE_ARRAY games_incompatible
BEGIN 
	~bg2~
 	~tob~
	~iwd2~
	~pst~
	~bg1~
	~totsc~
	~iwd1~
	~how~
	~totlm~
	~tutu~
	~tutu_totsc~
	~bgt~
	~ca~
	~iwd_in_bg2~
	~bgee~
	~bg2ee~
	~eet~
	~iwdee~
	~pstee~ 
END


// Creates a dummy item file
CREATE ~ITM~ ~Testfile~

// PATCHING ITEM TESTFILE
// ----------------------
COPY_EXISTING ~Testfile.ITM~ ~%MOD_FOLDER%~
SPRINT error ~Hello World!~

FOR (index = 0; VARIABLE_IS_SET $games_incompatible(~%index%~); ++index) BEGIN

	// Gets specific game shortcut
	TEXT_SPRINT game $games_incompatible(~%index%~)

	// Calls error 
	LPF ERR_EVALUATE_GAME_EXISTANCE 
		STR_VAR 
			game 	= EVAL ~%game%~
			message = EVAL ~%error%~
		END
END

```

"**SPRINT**" allows the use of _@integer_ values, e.g. `SPRINT error @1073741823` which can be used to raise an error in different languages.

🧭 [Use this link](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/errors%20and%20warnings/setup-games_incompatible.tp2) for a complete code example.

## WARN_EVALUATE_FILE_EXISTANCE
Since it's a dimorphic function, it can be used for outer and patching files.
To call this function outside of patching, use the keyword `LAF`. To call it inside patching, use the keyword `LPF`.

**Purpose:** Raises a warning if the specified file exists

**Parameters:**

_file_ 	➡️ The name of the file to check for existence

_message_ ➡️ The warning message to display upon file existence

### Example 1: Outer

```javascript
// Creates a file array
ACTION_DEFINE_ARRAY files 
BEGIN 
	~dlc/sod-dlc.zip~ 
	~sod-dlc.zip~ 
END

// OUTSIDE OF PATCHING
// -------------------
OUTER_SPRINT warning ~Hello World!~

// Checks all files
OUTER_FOR (index = 0; VARIABLE_IS_SET $files(~%index%~); ++index) BEGIN

	// Gets specific file
	OUTER_TEXT_SPRINT file $files(~%index%~)

	// Calls warning 
	LAF WARN_EVALUATE_FILE_EXISTANCE 
		STR_VAR 
			file 	= EVAL ~%file%~
			message = EVAL ~%warning%~
		END
END
```

"**OUTER_SPRINT**" allows the use of _@integer_ values, e.g. `OUTER_SPRINT warning @1073741822` which can be used to raise an warning in different languages.

🧭 [Use this link](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/errors%20and%20warnings/setup-files_existance.tp2) for a complete code example.

### Example 2: Patch

```javascript
// Creates a file array
ACTION_DEFINE_ARRAY files 
BEGIN 
	~dlc/sod-dlc.zip~ 
	~sod-dlc.zip~ 
END

// PATCHING ITEM TESTFILE
// ----------------------
COPY_EXISTING ~Testfile.ITM~ ~%MOD_FOLDER%~
SPRINT warning ~Hello World!~

// Checks all files
FOR (index = 0; VARIABLE_IS_SET $files(~%index%~); ++index) BEGIN

	// Gets specific file
	TEXT_SPRINT file $files(~%index%~)

	// Calls warning 
	LPF WARN_EVALUATE_FILE_EXISTANCE 
		STR_VAR 
			file 	= EVAL ~%file%~
			message = EVAL ~%warning%~
		END
END
```

"**OUTER_SPRINT**" allows the use of _@integer_ values, e.g. `OUTER_SPRINT warning @1073741822` which can be used to raise an warning in different languages.

🧭 [Use this link](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/errors%20and%20warnings/setup-files_existance.tp2) for a complete code example.

## WARN_EVALUATE_GAME_EXISTANCE
Since it's a dimorphic function, it can be used for outer and patching files.
To call this function outside of patching, use the keyword `LAF`. To call it inside patching, use the keyword `LPF`.

### Example 1: Outer

```javascript
// Creates an array with game shortcuts whose compatibilty with the mod is uncertain
ACTION_DEFINE_ARRAY games_insecure_compatibility
BEGIN 
	~bg2~
	~tob~
	~iwd2~
	~pst~
	~bg1~
	~totsc~
	~iwd1~
	~how~
	~totlm~
	~tutu~
	~tutu_totsc~
	~bgt~
	~ca~
	~iwd_in_bg2~
	~bgee~
	~bg2ee~
	~eet~
	~iwdee~
	~pstee~
END

// OUTSIDE OF PATCHING
// -------------------
OUTER_SPRINT warning ~Hello World!~

// Checks all game shortcuts
OUTER_FOR (index = 0; VARIABLE_IS_SET $games_insecure_compatibility(~%index%~); ++index) BEGIN

	// Gets specific game shortcut
	OUTER_TEXT_SPRINT game $games_insecure_compatibility(~%index%~)

	// Calls warning 
	LAF WARN_EVALUATE_GAME_EXISTANCE 
		STR_VAR 
			game 	= EVAL ~%game%~
			message = EVAL ~%warning%~
		END
END
```

"**OUTER_SPRINT**" allows the use of _@integer_ values, e.g. `OUTER_SPRINT warning @1073741822` which can be used to raise an warning in different languages.

🧭 [Use this link](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/errors%20and%20warnings/setup-games_insecure_compatibility.tp2) for a complete code example.

### Example 2: Patch

```javascript
// Creates an array with game shortcuts whose compatibilty with the mod is uncertain
ACTION_DEFINE_ARRAY games_insecure_compatibility
BEGIN 
	~bg2~
	~tob~
	~iwd2~
	~pst~
	~bg1~
	~totsc~
	~iwd1~
	~how~
	~totlm~
	~tutu~
	~tutu_totsc~
	~bgt~
	~ca~
	~iwd_in_bg2~
	~bgee~
	~bg2ee~
	~eet~
	~iwdee~
	~pstee~
END

// PATCHING ITEM TESTFILE
// ----------------------
COPY_EXISTING ~Testfile.ITM~ ~%MOD_FOLDER%~
SPRINT warning ~Hello World!~

// Checks all game shortcuts
FOR (index = 0; VARIABLE_IS_SET $games_insecure_compatibility(~%index%~); ++index) BEGIN

	// Gets specific game shortcut
	TEXT_SPRINT game $games_insecure_compatibility(~%index%~)

	// Calls warning 
	LPF WARN_EVALUATE_GAME_EXISTANCE 
		STR_VAR 
			game 	= EVAL ~%game%~
			message = EVAL ~%warning%~
		END
END
```

"**OUTER_SPRINT**" allows the use of _@integer_ values, e.g. `OUTER_SPRINT warning @1073741822` which can be used to raise an warning in different languages.

🧭 [Use this link](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/errors%20and%20warnings/setup-games_insecure_compatibility.tp2) for a complete code example.

## WARN_EVALUATE_MOD_EXISTANCE
Since it's a dimorphic function, it can be used for outer and patching files.
To call this function outside of patching, use the keyword `LAF`. To call it inside patching, use the keyword `LPF`.

**Purpose:** Raises a warning if the specified WeiDU mod and component is detected

**Parameters:**

_tp2_ ➡️ The WeiDU mod modTp2Name identifier to check for existence

_component_ ➡️ The WeiDU mod component number to check for existence

_message_ ➡️ The warning message to display if the specified mod and component is detected

### Example 1: Outer
```js
// OUTSIDE OF PATCHING
// -------------------
OUTER_SPRINT warning 		~No mod warning!~
OUTER_SPRINT modTp2 		~hello_world.tp2~
OUTER_SET modComponent 		= 1

// Calls warning
LAF WARN_EVALUATE_MOD_EXISTANCE 
	INT_VAR
		component = ~%modComponent%~
	STR_VAR
		tp2 	= EVAL ~%modTp2%~
		message = EVAL ~%warning%~
	END
```

🧭 [Use this link](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/errors%20and%20warnings/setup-mod_existance.tp2) for a complete code example.

### Example 2: Patch
```js
// PATCHING ITEM TESTFILE
// ----------------------
COPY_EXISTING ~Testfile.ITM~ ~%MOD_FOLDER%~
SPRINT warning 		~No mod warning!~
SPRINT modTp2 		~hello_world.tp2~
SET modComponent 	= 1

// Calls warning
LPF WARN_EVALUATE_MOD_EXISTANCE 
	INT_VAR
		component = ~%modComponent%~
	STR_VAR
		tp2 	= EVAL ~%modTp2%~
		message = EVAL ~%warning%~
	END
```

🧭 [Use this link](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/errors%20and%20warnings/setup-mod_existance.tp2) for a complete code example.

# List of @integer values
This is not implemented in the library itself, but [this list](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Error%20and%20Warning%20List/WeiDU_external_TRA_Errors_and_Warnings.pdf) of error and warning messages shows what I use in my mods.
It is intended for messages that make sense in different languages.
Here you can find examples of a [warning tra file](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/errors%20and%20warnings/en_US/!_warnings.tra) and an [error tra file](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/errors%20and%20warnings/en_US/!_errors.tra).
The reason why I think this is valuable can be found [here](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Error%20and%20Warning%20List/WeiDU_external_TRA_Errors_and_Warnings.txt).