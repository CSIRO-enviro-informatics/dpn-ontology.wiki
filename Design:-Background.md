# Background

The Data Provider Node ontology was developed as part of the eReefs project. A requirement in eReefs is to be able to discover Data Providers Node services and datasets and validating their conformance and availability to the overall [eReefs information architecture](https://research.csiro.au/ereefs/ereefs-data/). The eReefs information architecture was envisaged as shown in the figure below via a distributed system where several Data Provider Nodes (DPNs) would be orchestrated to facilitate access to data via agreed conventions. The experience in the past was that having a centralised information system limits the reuse of the overall system and that actually these nodes already exist, so leveraging them was required rather than changing current governance arrangements and practices. 

![eReefs info architecture](https://confluence.csiro.au/public/ER/files/263487495/263488412/1/1363227621157/eR-architecture-highest-level.png)

The establishment or realisation of DPNs conceptually would allow for these DPNs to be reused in other contexts thus promoting maximal reuse of the information infrastructure as depicted in the figure below:
![DPNs](https://confluence.csiro.au/public/ER/files/263487495/263488411/1/1363227725260/eR-architecture-DPN-reuse.png)

To meet this requirement, a catalogue of services and datasets is needed, but also lightweight metadata about the services, DPN, service interfaces, Dataset content, provenance, and physical endpoints. 

Key enablers are tools that a DPN can use to provide appropriate metadata about their datasets as well as metadata to services to access those dataset and for DPNs to verify and validate whether their systems conform to the eReefs conventions (or any other conventions if/when required).




An approach is to define a format/model/schema that is machine-readable and semantically rich so that tools can be used to automate the discovery of services and datasets. We propose lightweight RDF/OWL ontologies to describe the services and datasets a data provider may host and publish as a mechanism for capturing the appropriate metadata for a DPN. The semantic service descriptions can then be used to verify and validate a DPN according to the eReefs conventions. Meeting eReefs conventions means that a DPN can then be integrated as part of the eReefs information architecture. It also enables tooling to be developed to perform automated discovery of services and datasets, as well as begin to do semantic brokering between user request for datasets and DPN datasets.



The DPN ontology currently defines a minimal set of classes required to describe a data provider node, its services/service interfaces and datasets. Dataset descriptions using just the above DPN-O is currently just a stub. There is a DPN-O: DS Module - Semantic descriptions of datasets which allows for a dataset to be modelled in a particular way, but this may vary depending on use cases and community ideas about datasets (this may have some possible integration points with SIRF).
We have initially used hRESTS / WSMO lite as a starting point for describing Services and defined additional classes and properties for describing a DPN. The main idea of the DPN ontology: Node, ServiceInterface, Service, Dataset. The figure below shows the main classes and their relationships.