[_Gameplay Wiki Main Article_](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/GameWiki-Company)

***

## Commands : 

* [`COMPANY_GET`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Server-Client-Command-List#company_get) 
* [`COMPANY_NEW`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Server-Client-Command-List#company_new) 
* [`COMPANY_RENAME`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Server-Client-Command-List#company_rename) 

## Debug Commands : 

* [`DBG_COMPANY_SET_BALANCE`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Server-Client-Command-List#dbg_company_set_balance) 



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