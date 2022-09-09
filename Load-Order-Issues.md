Most load order issues are caused from outdated practices. For the most part load orders shouldn't matter with most mods, but when in doubt move Simple Ammunition Remastered(SAR) lower in the mod order.

**Adding Defs through PatchOperationAdd**

If a mod is adding Defs through a patch operation then there is a chance that it won't exist yet to be patched, if this happens the you will get an error like this:

  _Verse.PatchOperationAdd(xpath="Defs/ThingDef[defName="VWEFT_Gun_SalvagedLaserRevolver"]"): Failed to find a node with the given xpath_

User solution: Move SAR lower so the Def exists to be patched.

Modder solution: Conditionally add your Defs using LoadFolders or MayRequire so they exist before patching happens. If more complex logic is needed then you can just add your Def normally and then PatchOperationRemove it.

**Comps Node**

If a mod is adding a component to a weapon then it need to check for a comps node. If it adds comps node without checking it will make this error:

  _XML error: Duplicate XML node name comps in this XML block:_

User solution: Move SAR lower since it has safety checks for every patch.

Modder solution: Have a safety check before your patch to add the comps node, then add to the comps node.

**Tech Limiting Mods**

We have not tested any Tech Limiting mods yet, depending on how they work they may need to be loaded after SAR.