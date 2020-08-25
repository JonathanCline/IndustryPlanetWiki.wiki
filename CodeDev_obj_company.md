[_Gameplay Wiki Main Article_](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/GameWiki-Company)

***
## Company Specific `<command>` Types

#### Make New Company 

```XML
<command cmd = "COMPANY_NEW" >
  <name> ~ name of the company to create ~ </name>
</command>
```

Returns `obj_company` `<data>` node on success. If the player already has a company made then the old company will be transferred to an AI player. 


#### Rename Company 

```XML
<command cmd = "COMPANY_RENAME" >
  <name> ~ new name ~ </name>
</command>
```



***

## `<data>` Node Structure 

```XML
<data>
  <obj_company>
    <id> ~ Server assigned company ID, these are unique between clients and persistent between sessions ~ </id>
    <name> ~ Company name ~ </name>
    <net_worth> ~ Net worth of the company ~ </net_worth>
  </obj_company>
</data>
```