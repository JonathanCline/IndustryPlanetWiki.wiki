## Commands : 

### JOIN_GAME

```XML
<command cmd = "JOIN_GAME"/>
```

#### On Success 
[`obj_company`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/CodeDev_obj_company) data

#### On Failure
```XML
<data>
  <bad_command>JOIN_GAME</bad_command>
</data>
```


***

### GET_COMPANY

Requests company display information from the server.

```XML
<command cmd = "GET_COMPANY" >
  <arg> ~ company ID ~ </arg>
</command>
```

#### On Success 
[`obj_company`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/CodeDev_obj_company) data 

#### On Failure
```XML
<data>
  <bad_command>GET_COMPANY</bad_command>
</data>
```


***

### GET_BUILDING

Requests building display information from the server.

```XML
<command cmd = "GET_BUILDING" >
  <arg> ~ building ID ~ </arg>
</command>
```

#### On Success 
[`obj_building`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/CodeDev_obj_building) data 

#### On Failure
```XML
<data>
  <bad_command>GET_BUILDING</bad_command>
</data>
```


***

### GET_MACHINE

Requests machine display information from the server.

```XML
<command cmd = "GET_MACHINE" >
  <arg> ~ Building ID ~ </arg>
  <arg> ~ Machine ID ~ </arg>
</command>
```

#### On Success 
[`obj_machine`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/CodeDev_obj_machine) data 

#### On Failure
```XML
<data>
  <bad_command>GET_MACHINE</bad_command>
</data>
```

