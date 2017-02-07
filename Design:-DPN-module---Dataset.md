Status of page: Experimental

![DPN Dataset](https://confluence.csiro.au/public/ER/files/263487673/263488895/1/1390357568547/dpn-dataset.png)

The above diagram illustrates the DPN Dataset class model for describing a scientific dataset as required by eReefs. It allows capture of related observation types, spatial and temporal extents and additional metadata about the source for a given scientific dataset. This addressed Requirement 3 from the above.

It aligns the definition of a dataset with DCAT Dataset class (see http://www.w3.org/TR/vocab-dcat/), but adds 3 extra relationships that are relevant.

relationship to dpn:Observation class: This allows the feature, quantity kind and substance or taxon relationships to be captured for a given parameter within a Dataset, e.g. Chlorophyll-a concentration of water. For eReefs, the Water Quality vocabulary will be used as the fillers.
relationship to a spatial definition: This allows the spatial extend of the dataset to be described, e.g. a bounding box, or point. In this case we're extending the WGS84 geo ontology (see http://www.w3.org/2003/01/geo/). The spatial property extends the DC Terms ontology property dcterms:spatial.
relationship to a temporal definition: This allows the dataset's observations start and end time to be captured. The temporal property extends the DC Terms ontology property dcterms:temporal.
Where possible, we have tried to align these ontology definitions to existing definitions, i.e. DCAT, DC terms, WGS84, WQ vocabs/ontologies. DC ontologies are used for their properties as annotations of its source and the organisations. 

Other existing vocabularies that might be considered are: 

GeoSPARQL http://www.opengis.net/ont/geosparql 
NeoGeo 
geometry http://geovocab.org/geometry 
spatial relations http://geovocab.org/spatial 
(Draft) W3C Locations and Addressing http://www.w3.org/ns/locn 
this draft is primarily from INSPIRE but now has W3C namespace
(Draft) ISO ontologies (lots of baggage/imports)
spatial http://def.seegrid.csiro.au/isotc211/iso19107/2003/geometry 
temporal  http://def.seegrid.csiro.au/isotc211/iso19108/2006/temporal