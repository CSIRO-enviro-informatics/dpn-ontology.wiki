```
@prefix owl:     <http://www.w3.org/2002/07/owl#> .
@prefix dpn:     <http://purl.org/dpn#> .
@prefix rdfs:    <http://www.w3.org/2000/01/rdf-schema#>.
@prefix org:     <http://www.w3.org/ns/org#> .
@prefix foaf:    <http://xmlns.com/foaf/0.1/> .
@prefix vcard:   <http://www.w3.org/2006/vcard/ns#> .

:data-gov-au-node a dpn:Node ;
  rdfs:label "data.gov.au Data Provider Node"^^xsd:string ;
      dc:publisher :DataGovAu ;
      dpn:exposesService :DataGovAuGeoserver .

:DataGovAuGeoserver a dpns:GeoServer ;
      rdfs:label "data.gov.au Geoserver"^^xsd:string ;
      dpn:endpoint <http://data.gov.au/geoserver> ;
      dpn:hostsDataset <http://data.gov.au/dataset/vic-suburb-locality-boundaries-psma-administrative-boundaries> ;
      dpn:node :data-gov-au-node .

:DataGovAu a org:Organization ;
      rdfs:label "data.gov.au"^^xsd:string ;
      dpn:contactPoint :DeptPrimeMinisterAndCabinet ;
      dpn:hostsNode :data-gov-au-node .

:DeptPrimeMinisterAndCabinet a vcard:Organization ;
      rdfs:label "Department of the Prime Minister and Cabinet"^^xsd:string ;
      vcard:email <spatial@pmc.gov.au> .

:PSMA a org:Organization ;
      rdfs:label "PSMA"^^xsd:string ;

<http://data.gov.au/dataset/vic-suburb-locality-boundaries-psma-administrative-boundaries> a dpn:Dataset;
      rdfs:label "VIC Suburb/Locality Boundaries 
          - PSMA Administrative Boundaries"^^xsd:string ;
      dpn:hostedBy :DataGovAu ;    dpn:owner :PSMA .
```