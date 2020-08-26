# Structure 

```XML
<package>
  <name> ~ Package name ~ </name>
  <author> ~ Package author name ~ </author>
  <description> ~ Package description ~ </description>
  <version> ~ Package version ~ </version>
  <min_game_version> ~ Minimum required game version ~ <min_game_version>
</package>
```

*** 

The `package.xml` file is used to define general package information. All of the XML nodes shown above MUST be present for the package to compile. The `<description>` field can be left empty but all other fields MUST have data. Error messages from the compiler should help debug faulty XML. 

The `<min_game_version>` node is important to get right if you are developing a package using newer parts of the package specification. The game versioning uses a three part format : "~MAJOR~.~MINOR~.~PATCH~" . however, **the min_game_version node only uses the MAJOR and MINOR version numbers**. Packages are guaranteed to remain valid for any game version after the `<min_game_version>` value until the next MAJOR version update. I will try to keep it stable between major versions but I cannot 100% guarantee this stability. Tools to ease the major version transition may be provided if manual conversion would be tedious. 

The `<version>` node defines the package version. This must follow a "~MAJOR~.~MINOR~" format (IE "2.6"). Although not currently implemented, this version value will be used to help with adding interactions between different packages. Once inter-package interactions are implemented I will update this paragraph to reflect this. 