WIP

## Definition 

_see [`building_def`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Package-building_def)_

*** 


## Data Struct 

```XML
<data>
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
</data>
```

The `<machines>` node will contain a variable number of `<machine>` nodes. 