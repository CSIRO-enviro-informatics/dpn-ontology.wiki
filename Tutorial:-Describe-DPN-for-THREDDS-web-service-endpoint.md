This tutorial provides a walkthrough on creating a DPN description for a THREDDS web service endpoint. This example uses content from [this example wiki page](https://github.com/CSIRO-LW-LD/dpn-ontology/wiki/Example:-eReefs-Hydrodynamic-Node) and will present the RDF description as RDF Turtle-syntax.


# Preparation 

## Mise-en-place

Gather information about the THREDDS service endpoint. You will need:
* THREDDS Web service endpoint
* Catalog endpoint for the stem of the dataset
* Organisation, project or institution name for the Node
* Contact details for the node
* Dataset labels and names


# Describing the DPN


## Start the Node description

Describe a contact for the Data Provider Node and the affiliation with a group.

```
dpn-hy-bgc:FarhanRizwi
      rdf:type foaf:Person ;
      rdfs:label "Farhan Rizwi"^^xsd:string ;
      skos:prefLabel "Farhan Rizwi"^^xsd:string ;
      vcard:email <mailto:example.no-reply@csiro.au> .

<http://ereefs.info/id/group/csiro-coastal>
      rdf:type org:Organization ;
      rdfs:label "CSIRO Coastal Modelling Group"^^xsd:string ;
      dpn:contactPoint dpn-hy-bgc:FarhanRizwi ;
      dpn:hostsNode <http://ereefs.info/id/node/hydrodynamic-bgc> ;
      org:hasMember dpn-hy-bgc:FarhanRizwi .
```

Start a Data Provider Node.

```
<http://ereefs.info/id/node/hydrodynamic-bgc>
      rdf:type dpn:Node ;
      rdfs:label "CSIRO Environmental Modelling Data Node"^^xsd:string ;
      dcterms:publisher <http://ereefs.info/id/group/csiro-coastal> ;
      dpn:exposesService <http://ereefs.info/id/service/MODEL_THREDDS_Service> .
```

Hang on to the URI for the node via dpn:exposesService

## Define the Service

Define the service description using the URI from previous step. Add the endpoint to the service. For THREDDS, use dpns:THREDDS as the reference to the Web Service implementation definition. Add a reference to the node via dpn:node property.

```
<http://ereefs.info/id/service/MODEL_THREDDS_Service>
      rdf:type dpns:THREDDS ;
      rdfs:label "Hydrodynamic node thredds service"^^xsd:string ;
      dpn:endpoint <http://dapds00.nci.org.au/thredds> ;
      dpn:node <http://ereefs.info/id/node/hydrodynamic-bgc> .
```

## Define the Dataset(s) instance

``` 
<http://ereefs.info/data/gbr1>
      rdf:type dpn:Dataset ;
      rdfs:label "GBR1 hydrodynamic model"^^xsd:string ;
      skos:altLabel "gbr1_2.0"^^xsd:string .
```

## (Optional) Define the endpoint for the catalog

Add details for the catalog endpoint. For this example we use the dpns:ThreddsCatalog which specialises from dpn:Catalog. This allows applications to understand where the THREDDS catalog XML file is located associated with the dataset stem and provides info to begin indexing/harvesting.

```
dpn-hy-bgc:hy-bgc-thredds-catalog
      rdf:type dpns:ThreddsCatalog ;
      rdfs:label "hy-bgc-thredds-catalog"^^xsd:string ;
      dpn:endpoint <http://dapds00.nci.org.au/thredds/catalog.xml> .
```

## Finish off the Service description

``
<http://ereefs.info/id/service/MODEL_THREDDS_Service>
      rdf:type dpns:THREDDS ;
      rdfs:label "Hydrodynamic node thredds service"^^xsd:string ;
      dpn:endpoint <http://dapds00.nci.org.au/thredds> ;
      dpn:node <http://ereefs.info/id/node/hydrodynamic-bgc> .
      **dpn:hostsDataset <http://ereefs.info/data/gbr1> ;**
      **dpn:catalog dpn-hy-bgc:hy-bgc-thredds-catalog ;**
``

## Finish off the Node description
```
<http://ereefs.info/id/node/hydrodynamic-bgc>
      rdf:type dpn:Node ;
      rdfs:label "CSIRO Environmental Modelling Data Node"^^xsd:string ;
      dcterms:publisher <http://ereefs.info/id/group/csiro-coastal> ;
      **dpn:exposesService <http://ereefs.info/id/service/MODEL_THREDDS_Service> .**
```
