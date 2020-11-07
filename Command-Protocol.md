## TOC


*** 

## Command Structure



```XML
<command cmd = " ~ Command Type ~ " id = " ~ optional local ID ~ ">
  <arg> ~ Arguement 1, if the command has one ~ </arg>
  <arg> ~ Arguement 2, if the command has one ~ </arg>
  <arg> ~ Arguement 3, if the command has one ~ </arg>
  ...
</command>
```

***

## Responding to commands


Commands that are successfully processed will return a data structure or some other piece of information to show that the command was successfully processed. 

If a command fails or is malformed then a `<bad_command>` `<data>` node will be returned. Here is the layout for this structure. 

```XML
<data>
  <bad_command>
    <command> ~ the cmd attribute value for the failed command ~ </command>
    <error> ~ a short string with the error that occured, usually "BAD_COMMAND" or "BAD_ARGUEMENT" ~ </error>
    <description> ~ a short description of why the command failed ~ </description>
  </bad_command>
</data>
```