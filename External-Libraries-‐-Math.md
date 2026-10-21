# Math
📚 The library **math.tph** can be [found here.](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/tree/main/misc/Libraries)

The tests were done with WeiDU v249 64-bit. There is no guarantee that the library works on a WeiDU 32-bit version.

This library is designed to handle and offer mathematical operations. It has the potential to grow as my personal demand for more features increases.

The library has been **tested on Windows 11** and is likely to work on other operating systems, such as Linux and macOS. It may also work on older versions of Windows.

## DIVISION_ROUNDING
Since it's a dimorphic function, it can be used for outer and patching files.
To call this function outside of patching, use the keyword `LAF`. To call it inside patching, use the keyword `LPF`.

******Purpose:****** Takes two numbers and returns the result rounded up or rounded down after division.

******Parameters:******

___dividend___ ➡️  The number which is divided by divisor

___divisor___	➡️ The number which divides the dividend

___mode___	➡️ Mode "___floor___" rounds down and mode "___roof___" rounds up.

___result___	➡️ Returns the result of division

### Example: Outer

```javascript
// -- EXAMPLE: Rounds down (10/3 = 3,333 -> 3)
OUTER_SPRINT ~myMode~ ~floor~

LAF ~DIVISION_ROUNDING~
	INT_VAR
		dividend 	= 10
		divisor		= 3
	STR_VAR
		mode		= EVAL ~%myMode%~
	RET
		myResult 	= result
END

PRINT ~Rounded down: %myResult%~

// -- EXAMPLE: Rounds up (10/3 = 3,333 -> 4)
OUTER_SPRINT ~myMode~ ~roof~

LAF ~DIVISION_ROUNDING~
	INT_VAR
		dividend 	= 10
		divisor		= 3
	STR_VAR
		mode		= EVAL ~%myMode%~
	RET
		myResult 	= result
END

PRINT ~Rounded up: %myResult%~
```
Negative numbers as arguments have also been tested successfully.

🧭 [Use this link](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/math/DivisionRoundingOuter/setup-Math.tp2) for a complete code example.

### Example: Patch

```javascript
// Creates a dummy item file
CREATE ~ITM~ ~Testfile~

// PATCHING ITEM TESTFILE
// ----------------------
COPY_EXISTING ~Testfile.ITM~ ~%MOD_FOLDER%~

// -- EXAMPLE: Rounds down (10/3 = 3,333 -> 3)
SPRINT ~myMode~ ~floor~

LPF ~DIVISION_ROUNDING~
	INT_VAR
		dividend 	= 10
		divisor		= 3
	STR_VAR
		mode		= EVAL ~%myMode%~
	RET
		myResult 	= result
END

PATCH_PRINT ~Rounded down: %myResult%~

// -- EXAMPLE: Rounds up (10/3 = 3,333 -> 4)
SPRINT ~myMode~ ~roof~

LPF ~DIVISION_ROUNDING~
	INT_VAR
		dividend 	= 10
		divisor		= 3
	STR_VAR
		mode		= EVAL ~%myMode%~
	RET
		myResult 	= result
END

PATCH_PRINT ~Rounded up: %myResult%~

```
Negative numbers as arguments have also been tested successfully.

🧭 [Use this link](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/math/DivisionRoundingPatch/setup-Math.tp2) for a complete code example.