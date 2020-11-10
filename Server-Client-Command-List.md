[_Command Protocol_](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Server-Client-Command-List#command-protocol-) 

# TOC 

### Commands 

* [`BUILDING_GET`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Server-Client-Command-List#BUILDING_GET)
* ['BUILDING_NEW'](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Server-Client-Command-List#BUILDING_NEW)

* [`COMPANY_GET`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Server-Client-Command-List#COMPANY_GET)
* [`COMPANY_NEW`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Server-Client-Command-List#COMPANY_NEW) 
* [`COMPANY_RENAME`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Server-Client-Command-List#COMPANY_RENAME)

* [`MACHINE_GET`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Server-Client-Command-List#MACHINE_GET)

* [`MAP_GET`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Server-Client-Command-List#MAP_GET)

* [`TILE_GET`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Server-Client-Command-List#TILE_GET)

* [`PACKAGES_GET`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Server-Client-Command-List#PACKAGES_GET)

* [`PLAYERLIST_GET`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Server-Client-Command-List#PLAYERLIST_GET)


### Admin Commands

* [`ADMN_KICK_PLAYER`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Server-Client-Command-List#ADMN_KICK_PLAYER)


### Debug Commands 

* [`DBG_BUILDING_NEW`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Server-Client-Command-List#DBG_BUILDING_NEW) 
* [`DBG_MACHINE_NEW`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Server-Client-Command-List#DBG_MACHINE_NEW) 

* [`DBG_COMPANY_SET_BALANCE`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Server-Client-Command-List#DBG_COMPANY_SET_BALANCE) 

***

# Commands : 

## JOIN_GAME

```XML
<command cmd = "JOIN_GAME"/>
```

#### On Success 
If the player already has a company created : 

[`obj_company`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Dev-obj_company)

If the player does not have a company created already, this will return the command [`COMPANY_NEW`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Server-Client-Command-List#COMPANY_NEW)

#### On Failure
```XML
<data>
  <bad_command>JOIN_GAME</bad_command>
</data>
```



***

## BUILDING_GET

Requests building information from the server.

```XML
<command cmd = "BUILDING_GET" >
  <arg> ~ building ID ~ </arg>
</command>
```

#### On Success 
[`obj_building`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Dev-obj_building) data 

***

## BUILDING_NEW

Attempts to create a new construction site for a building at the provided tile coordinates.

```XML
<command cmd = "BUILDING_NEW" >
  <arg> ~ building definition ID ~ </arg>
  <arg> ~ owning company ID ~ </arg>
  <arg> ~ tile X ~ </arg>
  <arg> ~ tile Y ~ </arg>
</command>
```

#### On Success 
[`obj_building`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Dev-obj_building) data 




***

## COMPANY_NEW

```XML
<command cmd = "COMPANY_NEW" >
  <arg> ~ name of the company to create ~ </arg>
</command>
```

#### On Success

[obj_company](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Dev-obj_company) `<data>` node.


***

## COMPANY_RENAME 

```XML
<command cmd = "COMPANY_RENAME" >
  <name> ~ new name ~ </name>
</command>
```

#### On Success

[obj_company](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Dev-obj_company) `<data>` node.


***

## COMPANY_GET

Requests company information from the server.

```XML
<command cmd = "COMPANY_GET" >
  <arg> ~ [ "" | "DEEP" | "RECURSIVE" ] 
  <arg> ~ company ID ~ </arg>
</command>
```
_see [get command](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Command-Get)_

#### On Success 
[`obj_company`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Dev-obj_company) data 


***

## BUILDING_GET

Requests building information from the server.

```XML
<command cmd = "BUILDING_GET" >
  <arg> ~ building ID ~ </arg>
</command>
```

#### On Success 
[`obj_building`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Dev-obj_building) data 


***

## MACHINE_GET

Requests machine information from the server.

```XML
<command cmd = "MACHINE_GET" >
  <arg> ~ Building ID ~ </arg>
  <arg> ~ Machine ID ~ </arg>
</command>
```

#### On Success 
[`obj_machine`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Dev-obj_machine) data 

***
# ADMIN COMMANDS 

### Explanation 

Admin commands can be only be used from an admin enabled account. These commands are different from the DEBUG commands as Admin commands are focused on server/game management rather than debugging and cheats.

*** 






***
# DEBUG COMMANDS 

### Explanation 

Debug commands can only be used when connected to a server as an admin. 


*** 

## DBG_BUILDING_NEW

Requests company information from the server.

```XML
<command cmd = "DBG_BUILDING_NEW" >
  <arg> ~ definition name ~ </arg> 
  <arg> ~ company ID to give the building to ~ </arg>
  <arg> ~ tile coordinate X (tile to place building on) ~ </arg>
  <arg> ~ tile coordinate Y (tile to place building on) ~ </arg>
</command>
```

#### On Success 
[`obj_building`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Dev-obj_building) data 


*** 

## DBG_COMPANY_SET_BALANCE

Requests company information from the server.

```XML
<command cmd = "DBG_COMPANY_SET_BALANCE" >
  <arg> ~ company ID ~ </arg> 
  <arg> ~ new balance ~ </arg>
</command>
```

#### On Success 
[`obj_company`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Dev-obj_company) data 





