This group of sections are written with a basic level of understanding of xml, if your new to this please check out the [vanilla xml tutorials](https://rimworldwiki.com/wiki/Modding_Tutorials/PatchOperations).

Most of the information here should also apply directly to other ammunition systems should someone want write patches for them.

# Folder Structure
***
[From Tynan himself](https://docs.google.com/document/d/e/2PACX-1vSOOrF961tiBuNBIr8YpUvCWYScU-Wer3h3zaoMrw_jc8CCjMjlMzNCAfZZHTI2ibJ7iUZ9_CK45IhP/pub) **File overriding** and **Conditional load folders** are the important parts to read.

The best way to figure out how this mod is put together is to look in LoadFolders.xml, most mod support is loaded this way. You may also notice that some ammo types are only loaded with some mods, and this can load them multiple times. The way LoadFolders works it'll overwrite the files each time they're added, so in the end they're only added once. While the attribute IfModActive supports an "or" function with commas, the way it's done makes it much more readable for anyone in the future.

