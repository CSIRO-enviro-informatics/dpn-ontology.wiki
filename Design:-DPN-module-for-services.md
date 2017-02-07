Status of module: v1, stable

Link: http://purl.org/dpn/services

# About 

This DPN module introduces DPN ontology extensions and vocabularies to facilitate web services descriptions in more detail. It provides vocabularies to well-known Web service implementations (e.g. GeoServer, THREDDS) and Web service interfaces (WMS, WFS, REST).

This module at v1 is stable and have been tested across many DPN descriptions. 

# Design

![DPN-O Services module](https://confluence.csiro.au/download/attachments/263487599/dpn-o-services.png?version=1&modificationDate=1486430413648&api=v2)

The DPN-O Services module currently features extension classes to the dpn:Service and dpn:ServiceInterface classes.

Extensions to dpn:Service (i.e. well-known web service implementations):
* GeoServer
* GeoNetwork
* MapServer
* THREDDS
* CSIRO PIDService
* SISSVoc

Extensions to dpn:ServiceInterface
* WFS
* WMS
* WCS
* OpenDAP
* Sensor Observation Service
* CSW
* HTTP (default for any web service)
