The Data Provider Node ontology (DPN-O) provides semantics about a DPN to be captured in terms of its organization, its datasets and their associated service implementations or interfaces. See [background](https://github.com/CSIRO-LW-LD/dpn-ontology/wiki/Design:-Background) for more details about rationale and approach.

The DPN-O contains classes to allow DPNs (institutions or sub- institutional groups) to be described. A DPN is conceptualised to host Services which have various Service Interfaces to Datasets. This conceptualisation enables statements to be made about the governance, implementations, content, conventions, and related entities. Having DPN-O descriptions means that we can start to index and build knowledge bases about services and datasets as well as its governance/access mechanisms. 

![DPN-O Design](https://confluence.csiro.au/public/ER/files/263487599/263488837/1/1383949682180/dpn-ontology.jpg)

In DPN-O, the definition of the dpn:Dataset and dpn: ServiceInterface classes are stubs, as they are expected to
be substituted by classes from existing and well-accepted ontologies, such as DCAT for downloadable datasets and
WSMO-lite service interfaces for service orchestration. 

The design of the DPN-O supports the descriptions of relationships between DPNs and the respective services,
datasets, and organisations. Therefore this allows the representation of actual governance arrangements, datasets
and their hosting arrangements, and technical deployments of data services.

DPN-O is publicly accessible here: http://purl.org/dpn

## Examples

![Example - Ocean Colour DPN](https://confluence.csiro.au/public/ER/files/263487552/263488199/5/1401859207050/oc-demo.png)

