# Sub-Wiki Table of Contents 

* [`package.xml`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Package-package-xml)
* [`buildList.xml`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Package-buildList) 
* [building](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Package-building)
* [item](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Package-item)
* [machine](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Package-machine)
* [resource](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Package-resource)
* [vehicle](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Package-vehicle)


*** 

# Overview 

Packages are the content delivery system for Industry Planet. All game content definitions are made and imported into the game through packages. Packages are "compiled" into a single `.xml` file before they can be loaded into the game. The system is designed to be simple to use so that ANYONE can create new content for Industry Planet and so that new official content can be added at a more reasonable pace. 


*** 

# Project Structure 

A raw package project should be put into its own folder. A file named [`package.xml`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Package-package-xml) supplies the more general information about the package such as the name, the author, version, and other general information about the package. 

A file named [`buildList.xml]`(https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Package-buildList) is used to instruct the package "compiler" where to find additional project files and to declare object definitions. 

Object definitions are started using an XML file. The XML file is declared as an object definition within a aforementioned [`buildList.xml`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Package-buildList) file. The contents of the XML file are read by the package loader and the definition type is then determined. 

References between definitions within package files are done using a string called the definition's `internal_name`. 


References to definitions within other packages are currently not well defined. Once these are well defined I will update this page. 
