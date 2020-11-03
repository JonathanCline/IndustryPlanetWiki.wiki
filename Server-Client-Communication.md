# The Protocol 

TCP is used exclusively for the actual internet protocol. This section is not about TCP but instead how data sent between client / server is structured. 

Communication is done entirely using XML structures. I will refer to a singular XML structure sent between the client and server as a XML packet. 
Each XML packet is structured as shown below : 

```XML
<iplanet from = " ~ UUID of the sender ~ " to = " ~ UUID of the reciever ~ " >
  ~ packet contents go here ~
</iplanet>
```

If a XML packet is received but the `<iplanet>::to` attribute is not the [UUID](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/UUID) of the actual receiver, the packet will be discarded. 

All data must be wrapped within the above structure or else it will be ignored by the receiver. 

Packet contents are processed from top to bottom. Each child of the root node `<iplanet>` must be one of the node types listed on this wiki page. If a node is found that is unrecognized, it will be ignored.

***

## On Join

The following data is expected immediately upon new connection:

```
<password length + uuid length>:<password>:<uuid>
```

Here is an example:

```
31:chicken:b251baf-1cca-a2-510bfd21
```

The server will close the new connection if the wrong password is provided.
The UUID provided will then be used to identify this particular client.


***



## Command 
[_list of commands_](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Server-Client-Command-List) 

Commands are used to relay user interactions from clients to the server or for the server to instruct the client to do something. 

Commands are structured as follows : 

```XML
<command cmd = " ~ name of the command to call ~ " id = " ~ this will be included in a response to this command ~ ">
  <arg> ~ arg 0 value ~ </arg>
  <arg> ~ arg 1 value ~ </arg>
  ...
</command> 
```

The number and required contents of `<arg>` nodes depends on the command being called. Consult the command's documentation for how many `<arg>` nodes to send. `<arg>` node contents are checked for validity (ie. that the text is a number) before being used. Bad inputs will result in a error XML packet returned to sender. See the `<message>` section lower on the page. (TODO: LINK)

The `id` attribute is used to associate one or more responses from the server with a request particular request from the client. This value of this doesn't matter so long as it is an unsigned integer no greater than 16 bits.

Below is an example of a packet containing a simple command : 

```XML
<iplanet from = "b251baf-1cca-a2-510bfd21" to = "11ae-172a-a1b2-2aa1bd21" >
  <command cmd = "SEND_CHAT_MESSAGE" >
    <arg>howdy</arg>
  </command> 
</iplanet>
```


## Message 

`<message>` nodes are used for informing the client / server. `<message>`s are categorized as `DEBUG`, `NOTICE`, or `ERROR`. Node contents are not made to be actionable but instead are mainly for logging purposes.

* `DEBUG` messages relay debug information.

* `NOTICE` messages relay general information.

* `ERROR` messages relay an error message.


Below is what a message node looks like : 
```XML
<message type = " ~ [DEBUG|NOTICE|ERROR] ~ ">
  ~ message contents ~
</message>
```


## Data 

`<data>` nodes are for holding data structures. These nodes are commonly used for returning data from a previous `<command>` node. How `<data>` nodes are internally structured is highly variable and dependent on the data being sent. Documentation for data node contents can be found on the wiki pages for the specific data type. The example below uses the data type [`obj_building`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Dev-obj_building).

Here is a sample communication between a client and server : 


Client -> Server
```XML
<iplanet from = "b251baf-1cca-a2-510bfd21" to = "11ae-172a-a1b2-2aa1bd21" >
  <command cmd = "FETCH_OBJECT" >
    <arg>building</arg>
    <arg>12</arg>
  </command> 
</iplanet>
```

Server -> Client
```XML
<iplanet from = "11ae-172a-a1b2-2aa1bd21" to = "b251baf-1cca-a2-510bfd21">
  <data id = ' ~ client determined ID used to associate one or more responses with a request ~ '>
    <building>
      <id>12</id>
      <def>6125</def>
      <owner>b251baf-1cca-a2-510bfd21</owner>
      <machines />
      <layout />
    </building>
  </data>
</iplanet>
```




