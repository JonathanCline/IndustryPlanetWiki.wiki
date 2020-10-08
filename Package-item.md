# XML API


### XML Template

```XML
<item>

	<iname></iname>
	<display_name></display_name>
	<description></description>

	<tag_list>
		<tag></tag>
		<tag></tag>
		<tag></tag>
		<tag></tag>
	</tag_list>

	<properties>
		<unit_mass></unit_mass>
		<unit_volume></unit_volume>

		<boiling_point></boiling_point>
		<brittleness></brittleness>
		<capacitance></capacitance>
		<conductivity></conductivity>
		<creep></creep>
		<dielectric_strength></dielectric_strength>
		<ductility></ductility>
		<freezing_point></freezing_point>
		<malleability></malleability>
		<specific_heat_capacity></specific_heat_capacity>
		<surface_roughness></surface_roughness>
		
	</properties>

</item>
```

# Lua API 

### Functions

```Lua
item.new()
```

```Lua
item.concept()
```

```Lua
item.register()
```

```Lua
item.lookup(definition_name)
```


### Item Concept

```Lua
item_concept = { { -- whitelist tags -- }, { -- blacklist tags -- } }
```

