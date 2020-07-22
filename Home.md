# Architecture Proposal (WIP)

_NOTE: This document will be migrated to Confluence once ready for public view._

## Authentication
![authentication](images/high-level-api-authentication.png)

## Datasets
![datasets](images/high-level-api-datasets.png)

## Versions
![versions](images/high-level-api-versions.png)

## Workspaces
![workspaces](images/high-level-api-workspaces.png)


## Key Concepts
* all dataset types will be stored in S3 as one or multiple files (under dataset
  ID prefix). Geospatial metadata (STAC) will be provided as file with dataset
  data files.
* data formats:
    * TIFF files for raster data
    * Geopackage SQLITE DB for vector data
    * LAS files (?) for Pointcloud
* proposed user interfaces are:
    * Web API (mostly asynchronous, non-blocking)
    * Python CLI using API
    * QGIS client via API or Web client using API


## Pros and Cons of Storing All Datasets as Files
### Pros
* upload to S3 doesn't need low latency connection while when using DB it is
  preferred (more robust upload of large vector datasets)
* no need to run dataset extract from DB which can be big job if dataset is large
* having one consistent way of handling of import and extract for all datasets
* consistent access permissions handling for all dataset types
* higher data upload/access performance of S3 comparing to DB
* possibility to use temporary pre-signed S3 URLs for dataset sharing
* S3 based storage is easier to CI/test then RDS

### Cons
* can't run dataset join queries between multiple dataset tables
* no revisions support
