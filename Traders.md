# Manual Patching with Vanilla
***
Patching traders is straight forward.

```
  <Operation Class="PatchOperationAdd">
    <xpath>Defs/TraderKindDef[defName="Base_Neolithic_Standard"]/stockGenerators</xpath>
    <value>
      <li Class="StockGenerator_SingleDef">
        <thingDef>FF_Ammunition_Primitive</thingDef>
        <countRange>300~500</countRange>
      </li>
    </value>
  </Operation>
```

# Auto Patching with Vanilla
***
This is untested, it should add ammo to every trader that sells neolithic weapons.

```
  <Operation Class="PatchOperationAdd">
    <xpath>Defs/TraderKindDef/stockGenerators/li[@Class="StockGenerator_WeaponsRanged" and maxTechLevelGenerate="Neolithic"]/..</xpath>
    <value>
      <li Class="StockGenerator_SingleDef">
        <thingDef>FF_Ammunition_Primitive</thingDef>
        <countRange>300~500</countRange>
      </li>
    </value>
  </Operation>
```

# Auto Patching with XML Extensions
***
Todo