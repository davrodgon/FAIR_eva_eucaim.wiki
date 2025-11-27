# FAIR EVA for EUCAIM 

FAIR EVA: Evaluator, Validator & Advisor (https://github.com/IFCA-Advanced-Computing/FAIR_eva) has been developed to check the FAIRness level of digital objects from different repositories or data portals. It requires the object identifier (preferably persistent and unique identifier) and the repository to check. It also provides a generic and agnostic way to check digital objects. FAIRness scores depend on completeness and correctness of metadata.

FAIR EVA for EUCAIM (https://bio.tools/fair_eva_4_eucaim) implements a completely customised version of FAIR EVA, trying to avoid as much as possible changes in the main code to avoid future compatibility issues. As the project advanced and EUCAIM’s metadata was updated, the plugging has been further developed and updated to the requirements, while keeping track with the original FAIR EVA updates.

## Goals
The goals of this service are:
* Evaluate the FAIRness of the EUCAIM datasets in the catalogue based on the RDA indicators.
* Provide feedback to the Data Holders to improve the fairness of their datasets

## Integration with EUCAIM
FAIR EVA for EUCAIM implements a dedicated FAIR EVA plugin, and comes with a tailored configuration to work with EUCAIM’s catalogue.  On top of this, some minor changes have been made to the main program (FAIR EVA) in order to cater for some of EUCAIM’s particular requirements. These are being reported to FAIR EVA main developers so there is no divergence in the future. Furthermore, along the development of FAIR EVA for EUCAIM, we have kept track of the development of the main package to avoid future maintainability problems, and we have provided feedback for future versions.

This plugin implements methods for the evaluation of the RDA indicators customised for EUCAIM use. Following FAIR EVA implementation it then provides feedback for each indicator, but on top of this, it also offers a simplified evaluation stating the top EUCAIM tier the dataset reaches (see deliverable D5.6). The current version supports the currently available EUCAIM catalogue, but also has a preview support for the planned changes in EUCAIM catalogue schema. 

Part of the evaluation is performed on the RDF graphs using SHACL shapes, both with existing SHACLs for DCAT-AP and HealthDCAT-AP, and with custom ones developed inside FAIR EVA for EUCAIM to check EUCAIM’s own parts of the schema. The latter are available for both versions of the catalogue mentioned above.

## Components
FAIR EVA is a web service that can be deployed as a stand-alone application or in a docker container. But the latter is preferred. On top of this different clients are provided. The list of independently deployable components available for EUCAIM use of FAIR EVA follows:

* Web Service: Core FAIR EVA evaluator, modified, adapted and configured for EUCAIM use.
* Web Client: User-friendly interface that supports queries for individual Datasets.
* CLI Client: Supports single dataset and batch evaluation. The latter produces output files, detailed below, and checks only new datasets, or the ones with metadata modified in the EUCAIM catalogue.

For deploying these components, three Docker images are available:
* Web service: fair_eva_service
* Web client: fair_eva_web
* Command line client: fair_eva_cli

These images have been optimised to reduce as much as possible their sizes. 
The command line client admits both a query for a single datasets with the dataset ID as input, and a batch mode that checks all the datasets in the catalogue.

## Getting started
### Configuration
The config.ini file contains all the configuration parameters. They are distributed in different sections. To customize your FAIR evaluator deployment. In principle, there is no need for the users to adjust any of the values, as they have already been customised for EUCAIM use. 

### Docker version deployment
To deploy FAIR EVA for EUCAIM web service in a Docker container, just run the latest image:

docker run --name=FAIR_EVA -dit --network host fair_eva_service

This will run as a service as long as it is not stopped, and will expose the services in the default ports 9090 and 5000. To change this use the usual Docker mechanism, e.g. “-p HOST_PORT:CONTAINER_PORT” .

In order to check the FAIRness tier and indicator details for a given dataset in EUCAIM catalog, run the CLI client in the following way (in the same host):

docker run  --network host fair_eva_cli -i DATASET_ID 

This is assuming the client runs in the same host, if not the “--api-endpoint” option must be used.

Similarly, to run the batch mode that checks all the datasets in the catalogue we use the client image:

docker run –network host -v OUTDIR:/FAIR_eva/faireva_out fair_eva_cli -b 

When using the standalone web client we will need a different Docker image. It is run as follows:

docker run fair_eva_web


## Limitations and future changes
* Scope: Currently limited to EUCAIM catalogue datasets.
* If Data Holders provide their own FDPs, any divergence with EUCAIM catalogue schema will limit the validity of the results.
* Performance: Batch evaluation may require significant resources for large catalogues.
* Previous results from batch execution need to be kept to avoid unnecessary checks.
* Future Changes: Adaptation needed for major schema updates or FAIR EVA upstream changes.

