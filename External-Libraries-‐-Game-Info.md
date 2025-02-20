# GameInfo

📚 The library **GameInfo.tph** can be [found here.](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/tree/main/misc/Libraries)

This library is designed to process specific game information that is not directly offered by [WeiDU](https://weidu.org/~thebigg/README-WeiDU.html) itself. It has the potential to grow as my personal demand for more features increases.

The library has been **tested on Windows 11** and is likely to work on other operating systems, such as Linux and macOS. It may also work on older versions of Windows.

It is important to note that the test results [found here](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/misc/Libraries/testcode/gameInfo/getGameIdentifierTestResults.txt) do not contain all possible tests. 

## GET_GAME_IDENTIFIER
Since it's a dimorphic function, it can be used for outer and patching files.
To call this function outside of patching, use the keyword `LAF`. To call it inside patching, use the keyword `LPF`.

