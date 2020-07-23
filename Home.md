# Architecture Proposal (WIP)

_NOTE: This document will be migrated to Confluence once ready for public view._


# Key Concepts
* all dataset types will be stored in S3 as one or multiple files (under dataset
  ID prefix). Geospatial metadata (STAC) will be provided as file with dataset
  data files.
* data formats:
    * COG GeoTIFF files for raster imagery
    * TIFF files for non-georeferenced imagery
    * Geopackage SQLITE DB for vector data
    * LAS files (?) for Pointcloud
* proposed user interfaces are:
    * Web API (mostly asynchronous, non-blocking)
    * Python CLI using API
    * QGIS client via API or Web client using API


# API
## Authentication
![authentication](images/high-level-api-authentication.png)

## Datasets
Dataset must be created before any data is uploaded. Dataset creation requires
properties like title, description, dataset type. Dataset creation request will
automatically add bunch of creation metadata like creation user, time ... .

New dataset is created by POST request method to `/datasets/` endpoint, can be
updated using PUT method and can be deleted by DELETE method.

![datasets](images/high-level-api-datasets.png)

## Dataset Versions and Patches
Dataset version is data container in particular version.

Before new dataset version or patch version is created, dataset upload must be
created using `/dataset/{id}uploads/` endpoint and POST request method. This
request will return temporary pre-signed S3 URLs for all dataset files and
mandatory geospatial metadata file.

Dataset files are uploaded using pre-signed S3 URLs directly to **Staging S3
Bucket**.  Once all data upload is finished, successful upload is confirmed by
PUT request setting `state=CREATED`.

Once dataset upload to Staging Bucket is finished, new dataset version can be
created by POST request to `/datasets/{id}/versions/` endpoint. This request
will trigger dataset validation first and if successful, dataset will be
migrated to **Storage S3 Bucket**.

In case of subsequent need to modify already existing dataset version or dataset
metadata (for example adding some additional imagery files or updating
metadata), dataset can be updated using PUT request method to
`/datasets/{id}/versions/` endpoint. In this case new dataset patch version is
created and dataset is modified by patch content (TODO: how to delete some
dataset files using patch ?). The same data validation process as during new
dataset version creation is applied for dataset patch version creation.

![versions](images/high-level-api-versions.png)

## Geospatial Desktop Workspaces
Workspace is pre-built geospatial desktop interface which can be used to check
and modify data in Staging S3 Bucket to meet validation requirements. This is
useful in case dataset validation is failing and Data Manager wants to avoid
re-upload of large dataset.

![workspaces](images/high-level-api-workspaces.png)

## Dataset Metadata
Data Lake implements [STAC Metadata
Specification](https://stacspec.org/STAC-api.html) for geospatial metadata
access. Metadata is always uploaded with dataset.

Root metadata catalog can be requested by GET request method to `/metadata/`
endpoint.

![metadata](images/high-level-api-metadata.png)



# Pros and Cons of Storing All Datasets as Files
## Pros
* upload to S3 doesn't need low latency connection while when using DB it is
  preferred (more robust upload of large vector datasets)
* no need to run dataset extract from DB which can be big job if dataset is large
* having one consistent way of handling of import and extract for all datasets
* consistent access permissions handling for all dataset types
* higher data upload/access performance of S3 comparing to DB
* possibility to use temporary pre-signed S3 URLs for dataset sharing
* S3 based storage is easier to CI/test then RDS

## Cons
* can't run dataset join queries between multiple dataset tables
* no revisions support
