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


# Example use

To use the DPN-O Services module, simply use the DPNS prefix (i.e. @prefix dpns: <http://purl.org/dpn/services#>) and add it as an import (owl:imports dpns:).

In describing a web service, reference the required web service implementation. e.g. THREDDS is shown in the example below:
```
<http://ereefs.info/id/service/MODEL_THREDDS_Service>
      rdf:type dpns:THREDDS ;
      rdfs:label "Hydrodynamic node thredds service"^^xsd:string ;
      dpn:catalog dpn-hy-bgc:hy-bgc-thredds-catalog ;
      dpn:endpoint <http://dapds00.nci.org.au/thredds> ;
      dpn:hostsDataset <http://ereefs.info/data/gbr1> , <http://ereefs.info/data/gbr4> , <http://ereefs.info/data/gbr4-da> , <http://ereefs.info/data/gbr1-bgc-924> , <http://ereefs.info/data/gbr4-bgc-924> , <http://ereefs.info/data/gbr4-bgc-926> ;
      dpn:node <http://ereefs.info/id/node/hydrodynamic-bgc> .
```
