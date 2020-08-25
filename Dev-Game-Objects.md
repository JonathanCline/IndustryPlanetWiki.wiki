## Object Types

* [obj_building](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Dev-obj_building)
* [obj_company](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Dev-obj_company)
* [obj_item](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Dev-obj_item)
* [obj_machine](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Dev-obj_machine)
* [obj_tile](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Dev-obj_tile)
* [obj_vehicle ](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Dev-obj_vehicle )


***

## General Design 

Game objects follow a mostly consistent principle. A definition object is used to define the "template" for an object. Game objects refer to a definition and contain the instance specific details for said object. The exceptions to this rule are `obj_company` and `obj_tile`.