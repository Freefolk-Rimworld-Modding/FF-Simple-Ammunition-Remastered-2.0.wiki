# Manual Patching with Vanilla
***
Manually patching scenarios is straight forward

```
  <Operation Class="PatchOperationAdd">
    <xpath>Defs/ScenarioDef[defName="Crashlanded"]/scenario/parts</xpath>
    <value>
      <li Class="ScenPart_StartingThing_Defined">
        <def>StartingThing_Defined</def>
        <thingDef>FF_Ammunition_Industrial</thingDef>
        <count>300</count>
      </li>
    </value>
  </Operation>
```

# Auto Patching with Vanilla
***
I still need to test this bit of code, but it should be straight forward. Every scenario with a revolver should have ammo added to it.

```
  <Operation Class="PatchOperationAdd">
    <xpath>Defs/ScenarioDef/scenario/parts[li/thingDef="Gun_Revolver"]</xpath>
    <value>
      <li Class="ScenPart_StartingThing_Defined">
        <def>StartingThing_Defined</def>
        <thingDef>FF_Ammunition_Industrial</thingDef>
        <count>150</count>
      </li>
    </value>
  </Operation>
```

This maybe faster, again I need to do some testing.

```
  <Operation Class="PatchOperationAdd">
    <xpath>Defs/ScenarioDef[scenario/parts/li/thingDef="Gun_Revolver"]/scenario/parts</xpath>
    <value>
      <li Class="ScenPart_StartingThing_Defined">
        <def>StartingThing_Defined</def>
        <thingDef>FF_Ammunition_Industrial</thingDef>
        <count>150</count>
      </li>
    </value>
  </Operation>
```

# Auto Patching with XML Extensions
***
Todo