## Basic Syntax 

```XML
<command cmd = "~DATA TYPE HERE~ _GET" >
  <arg> ~ [ "" | "DEEP" | "RECURSIVE" ]  ~ </arg>
  ~ Additional arg nodes depend on specific command type ~
</command>
``` 

### Example 

```XML
<command cmd = "COMPANY_GET" >
  <arg>DEEP</arg>
  <arg>172</arg>
</command>
``` 



*** 

## Get Types 

A regular `GET` command will return the data struct of the type requested. Any component data structs are returned in an abbreviated form. 

A "DEEP" `GET` command will return the data struct of the type requested. Any component data structs are returned in their full form. 

A "RECURSIVE" `GET` command will return the data struct of the type requested. All component data structs found in components of the type requested are returned in their full form.