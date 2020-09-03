# TOC 

### Debug Commands 
* [DBG_BUILDING_NEW](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Server-Client-Command-List#DBG_BUILDING_NEW) 

***

# Commands : 

*** 

## JOIN_GAME

```XML
<command cmd = "JOIN_GAME"/>
```

#### On Success 
If the player already has a company created : 

[`obj_company`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Dev-obj_company) data

Otherwise : 

**WIP**

#### On Failure
```XML
<data>
  <bad_command>JOIN_GAME</bad_command>
</data>
```


***

## COMPANY_NEW

```XML
<command cmd = "COMPANY_NEW" >
  <arg> ~ name of the company to create ~ </arg>
</command>
```

#### On Success

[obj_company](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Dev-obj_company) `<data>` node.


#### On Failure
```XML
<data>
  <bad_command>COMPANY_NEW</bad_command>
</data>
```

***

## COMPANY_RENAME 

```XML
<command cmd = "COMPANY_RENAME" >
  <name> ~ new name ~ </name>
</command>
```

#### On Success

[obj_company](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Dev-obj_company) `<data>` node.


#### On Failure
```XML
<data>
  <bad_command>COMPANY_RENAME</bad_command>
</data>
```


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

#### On Failure
```XML
<data>
  <bad_command>COMPANY_GET</bad_command>
</data>
```


***

## GET_BUILDING

Requests building information from the server.

```XML
<command cmd = "GET_BUILDING" >
  <arg> ~ building ID ~ </arg>
</command>
```

#### On Success 
[`obj_building`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Dev-obj_building) data 

#### On Failure
```XML
<data>
  <bad_command>GET_BUILDING</bad_command>
</data>
```


***

## GET_MACHINE

Requests machine information from the server.

```XML
<command cmd = "GET_MACHINE" >
  <arg> ~ Building ID ~ </arg>
  <arg> ~ Machine ID ~ </arg>
</command>
```

#### On Success 
[`obj_machine`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Dev-obj_machine) data 

#### On Failure
```XML
<data>
  <bad_command>GET_MACHINE</bad_command>
</data>
```



***
# DEBUG COMMANDS 
_these only work when used by a server admin_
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

#### On Failure
```XML
<data>
  <bad_command>DBG_BUILDING_NEW</bad_command>
</data>
```




