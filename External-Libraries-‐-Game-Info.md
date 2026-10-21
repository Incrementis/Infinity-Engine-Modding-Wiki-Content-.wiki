# Game Info

📚 The library **gameInfo.tph** can be [found here.](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/tree/main/misc/Libraries)

The tests were done with WeiDU v249 64-bit. There is no guarantee that the library works on a WeiDU 32-bit version.

This library is designed to process specific game information that is not directly offered by [WeiDU](https://weidu.org/~thebigg/README-WeiDU.html) itself. It has the potential to grow as my personal demand for more features increases.

The library has been **tested on Windows 11** and is likely to work on other operating systems, such as Linux and macOS. It may also work on older versions of Windows.

## GET_GAME_IDENTIFIER
Since it's a dimorphic function, it can be used for outer and patching files.
To call this function outside of patching, use the keyword `LAF`. To call it inside patching, use the keyword `LPF`.

It is important to note that the test results [found here](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/gameInfo/getGameIdentifierTestResults.txt) do not contain all possible tests. 

**Purpose:** Retrieves the game identifier or a group identifier as a string.

**Parameters:**

_asGroup_ ➡️ Integer value (default: 0).<br>
              0: Returns a single game identifier.<br>
              1: Returns a grouped game identifier (e.g., "iwd" for iwd, how, and totlm).<br>
              See the code for specific group combinations.  These combinations are based on<br>
              game checks found in: https://github.com/Gibberlings3/modding-resources/blob/master/code/cam/game_checks.tpa

_identifier_ ➡️  Returns the found identifier as a string.


### Example 1: Outer
```javascript
LAF GET_GAME_IDENTIFIER
	INT_VAR
		asGroup = 1
	RET
		myIdentifier = identifier
END

PRINT ~Group identifier: %myIdentifier%~
```

🧭 [Use this link](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/gameInfo/getGameIdentifierOuter/setup-gameInfo.tp2) for a complete code example.


### Example 2: Patch
```javascript
// PATCHING ITEM TESTFILE
// ----------------------
COPY_EXISTING ~Testfile.ITM~ override

// Default value of asGroup is 0
LPF GET_GAME_IDENTIFIER
	RET
		myIdentifier = identifier
END

PATCH_PRINT ~Single Identifier: %myIdentifier%~
```

🧭 [Use this link](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/gameInfo/getGameIdentifierPatch/setup-gameInfo.tp2) for a complete code example.

### Single identifiers
|Identifier|Full Name                                  |
|----------|-------------------------------------------|
|bg1       | Baldur's Gate 1                           |
|totsc     | Tales of the Sword Coast                  |
|soa       | Shadows of Amn                            |
|tob       | Throne of Bhaal                           |
|iwd       | Icewind Dale 1                            |
|how       | Heart of Winter                           |
|totlm     | Trials of the Lure Master                 |
|iwd2      | Icewind Dale 2                            |
|pst       | Planescape Torment                        |
|bgee      | Baldur's Gate Enhanced Edition            |
|sod       | Siege of Dragonspear                      |
|bg2ee     | Baldur's Gate 2 Enhanced Edition          |
|iwdee     | Icewind Dale Enhanced Edition             |
|pstee     | Planescape Torment Enhanced Edition       |
|tutu      | Baldur's Gate TUTU                        |
|tutu_totsc|Baldur's Gate TUTU Tales of the Sword Coast|
|bgt       | Baldur's Gate Trilogy                     |
|eet       | Enhanced Edition Trilogy                  |
|ca        |????|
|iwd-in-bg2| Icewind Dale in Baldur's Gate 2 ???       |

### Group identifiers
|Group-Identifier|One or all identifiers for group identifier|
|----------------|-------------------------------------------|
|iwd             | iwd, how, totlm                           |
|bg1             | bg1, totsc                                |
|bg2             | soa, tob                                  |
|tutu_gen        | tutu, tutu_totsc                          |
|ee              | bgee, bg2ee, iwdee, eet, pstee            |