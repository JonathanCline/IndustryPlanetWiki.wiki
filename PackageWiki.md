# Sub-Wiki Table of Contents  (OLD)

* [`package.xml`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Package-package-xml)
* [`buildList.xml`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Package-buildList) 

* [building](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Package-building)
* [item](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Package-item)
* [machine](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Package-machine)
* [recipe](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Package-recipe)
* [resource](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Package-resource)
* [vehicle](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Package-vehicle)

## Sub-Wiki Table of Contents  (NEW)

* [building](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/building-prototype)
* [layout](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/layout-prototype)
* [machine](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/machine-prototype)
* [texture](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/texture-prototype)


*** 

# Overview 

Packages are the content delivery system for Industry Planet. All game content definitions are made and imported into the game through packages. Packages are "compiled" into a single `.xml` file before they can be loaded into the game. The system is designed to be simple to use so that ANYONE can create new content for Industry Planet and so that new official content can be added at a more reasonable pace. 

Although not yet active, packages can be uploaded to and downloaded from the official game website. If your client implements a package manager (the official client does), then packages can be downloaded from within the game as well. 

Packages are referred to using an assigned UUID. Although I've taken a very laid-back approach to piracy, packages are implemented in such a way that users pirating Industry Planet will not be able to make or use them. The UUID is assigned by the official package web server when the package is officially published. A file hash is generated as well. When a package is loaded into the game, a hash is made and checked against the hash stored by the official package server. This, alongside the singular and well-defined "compiled" package file, should help to prevent users from downloaded malicious files.

*** 

# Project Structure 

A raw package project should be put into its own folder. A file named [`package.xml`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Package-package-xml) supplies the more general information about the package such as the name, the author, version, and other general information about the package. 

A file named [`buildList.xml`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Package-buildList) is used to instruct the package "compiler" where to find additional project files and to declare object definitions. 

Object definitions are started using an XML file. The XML file is declared as an object definition within a aforementioned [`buildList.xml`](https://github.com/JonathanCline/IndustryPlanetWiki/wiki/Package-buildList) file. The contents of the XML file are read by the package loader and the definition type is then determined. 

References between definitions within package files are done using a string called the definition's `internal_name`. 


References to definitions within other packages are currently not well defined. Once these are well defined I will update this page. 
