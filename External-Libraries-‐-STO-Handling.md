STILL IN WORK!
# StoHandling

📚 The library **StoHandling.tph** can be [found here.](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/tree/main/misc/Libraries)

This library is designed to handle specific STO type of files. It has the potential to grow as my personal demand for more features increases.

The library has been **tested on Windows 11** and is likely to work on other operating systems, such as Linux and macOS. It may also work on older versions of Windows.

## ADD_ITEMTYPES_IN_STO

**Purpose:** 
<br>
Adds a purchasable item type to specified STO files, either by filename or group name.
<br>
Allows for combined selection and inverted selection (exclusion) of STO files.

**Parameters:**

_itemtype_ ➡️The item type (category) as an integer value, used as a purchasable item type in STO.<br>
_invertSelection_ ➡️If set to 1, inverts the selection of STO files in groupStoArray and singleStoArray,
                   adding the item type to all STOs EXCEPT those specified in the arrays.<br>
_groupStoArray_ ➡️An array of STO names (not filenames, but strrefs), used to identify groups of STO files.<br>
_singleStoArray_ ➡️An array of STO filenames (resrefs), e.g., "KUOSWALD.sto" (without the ".sto" extension).<br>