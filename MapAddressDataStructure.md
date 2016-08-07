<!-- Copied from:  https://code.google.com/archive/p/osmand/wikis/MapAddressDataStructure.wiki  -->

Introduction
============

Many questions and issues are about the map data in the application. This article tries to explain some technical details of internal data format and data processing. It can be interesting for developers as well as non-developers, but this article requires knowledge and familiarity with the OSM data structure.
All the OsmAnd data is in ‘obf’ files. ‘obf’ files have a complex structure and can consist of multiple parts. The ‘obf’ file is in essence a “container” format containing multiple data blocks.
Currently obf files can contain (multiple) POI parts, (multiple) Map parts, (multiple) Transport parts and (multiple) Adress parts. This list of “funtional” parts can be extended in the future.
To combine, split off (extract) or delete some parts from the obf file, you can use ‘binary\_inspector’ console tool provided with OsmAndMapCreator. As a side note: It is not recommended at all to have/use ‘obf’ files of more than 2 Gb.

POI, Transport part
===================

Map part
========

Address part
============

1. How does mapcreator generate its list of all places that will appear later in OsmAnd’s offline address search? What objects are used in detail for that? What nodes with a place tag are included, and which are excluded?
> All places that are visible in OsmAnd as Cities are taken from nodes that have the tag place ([wiki.openstreetmap.org/wiki/Place]). Currently used are city, town, suburb, village, hamlet.

2. How does mapcreator handle an area polygon that is given via a relation with boundary=administrative? How do you associate a place given as a node with its boundary, when it is present in the OSM data?
> Simply saying: it works by name currently.
> Mapcreator tries to visit all boundaries and creates a closed (!) boundary from a relation or from separated ways and associate these with one of the name(s). After that it tries to match the place with a boundary name by way of an algorithm. Also there is an additional check that the boundary contains the place.
> If there are many boundaries of different admin\_level with the same name (containing each other, like district/town/region having the same name) the highest admin\_level with exact matching will be chosen.
> *TODO: More details should be here (about districts of the city …)*

3. Where is the documentation about which admin level is the correct one to build an association to a certain place node? Which countries prefer which admin l

  [wiki.openstreetmap.org/wiki/Place]: http://wiki.openstreetmap.org/wiki/Place