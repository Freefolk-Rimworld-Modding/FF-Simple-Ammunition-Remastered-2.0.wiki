This group of sections are written with a basic level of understanding of xml, if your new to this please check out the [vanilla xml tutorials](https://rimworldwiki.com/wiki/Modding_Tutorials/PatchOperations).

Most of the information here should also apply directly to other ammunition systems should someone want write patches for them.

# Folder Structure
***
[From Tynan himself](https://docs.google.com/document/d/e/2PACX-1vSOOrF961tiBuNBIr8YpUvCWYScU-Wer3h3zaoMrw_jc8CCjMjlMzNCAfZZHTI2ibJ7iUZ9_CK45IhP/pub) **File overriding** and **Conditional load folders** are the important parts to read.

The best way to figure out how this mod is put together is to look in LoadFolders.xml, most mod support is loaded this way. You may also notice that some ammo types are only loaded with some mods, and this can load them multiple times. The way LoadFolders works it'll overwrite the files each time they're added, so in the end they're only added once. While the attribute IfModActive supports an "or" function with commas, the way it's done makes it much more readable for anyone in the future.

There are several benefits to using LoadFolders, one of which is being able to load mods by ModID rather then Mod Name. It is surprising how often an author will change the name of their mod, but usually the ModID stays the same. Alternatively you can use [XmlExtensions.FindMod](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.FindMod) which supports ModID if you want to do it the old fashioned way.

Another benefit is being able to load files directly. With Defs it's a matter of patch order, if your def is added directly then order shouldn't matter. If you're adding your def through a patch then other mods need to come after so it can wait for the def to be patched in. As a rule of thumb, if your XPath is just "Defs" then you should probably look into using LoadFolders. It also lets us load language and texture files only when needed, unused textures theoretically still use memory and unused language information will throw translation errors which can be annoying to translators.