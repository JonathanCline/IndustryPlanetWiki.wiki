WIP

## Definition 

_see [`building_def`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Package-building_def)_


*** 

## Abbreviated Data Struct

```XML
<obj_building>
  <id> ~ building ID ~ </id>
  <def> ~ definition ID ~ </def>
</obj_building>
```

*** 

## Full Data Struct 

```XML
<obj_building>
  <id> ~ building ID ~ </id>
  <def> ~ definition ID ~ </def>
  <machines>
    <machine>
      <id> ~ machine ID ~ </id>
      <def> ~ machine definition ID ~ </def>
      <x> ~ machine x pos ~ </x>
      <y> ~ machine y pos ~ </y>
    </machine>
    ...
  </machines>
</obj_building>
```

The `<machines>` node will contain a variable number of `<machine>` nodes.  

When calling a deep/recursive GET command, the `<machine>` nodes will hold the complete [obj_machine](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Dev-obj_machine) data struct. 

***

