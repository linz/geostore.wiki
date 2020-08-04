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
    * Web client using API


# API
## Authentication
![authentication](images/high-level-api-authentication.png)

## Datasets
Dataset must be created before any data is uploaded. Dataset creation requires
properties like title, description, dataset type. Dataset creation request will
automatically add bunch of creation metadata like creation user, time ... .

### MVP 1
New dataset is created by Lambda function call from lightweight Python CLI.

Only limited amount of dataset properties, which doesn't exist in dataset STAC
metadata file, are passed in to this function. This is to avoid duplicate
storage and maintenance of the same information.

![datasets-mvp1](images/high-level-api-datasets-mvp1.png)

### Target Version
New dataset is created by POST request method to `/datasets/` endpoint, can be
updated using PUT method and can be deleted by DELETE method.

![datasets](images/high-level-api-datasets.png)


## Getting Dataset to S3
Before new dataset version (or patch version) is created, dataset must be
uploaded to **Data Lake Staging S3 Bucket (Target Version only)** or **Custom S3
Bucket**.

Custom Bucket can be any S3 bucket where Data Lake has read access permissions.
Upload is performed using any AWS CLI or GUI tools.

### MVP 1
Upload to Custom S3 Bucket is done using any S3 compatible client software.

![uploads-mvp1](images/high-level-api-uploads-mvp1.png)

### Target Version
Upload to Custom S3 Bucket is done using any S3 compatible client software.

Upload to Data Lake Staging S3 Bucket must be started by POST request to
`/uploads/` endpoint. This request will return temporary pre-signed S3 URLs for
all dataset files and mandatory geospatial metadata file and upload URL which
will be used in next step.

Then, dataset files are uploaded using pre-signed S3 URLs directly to Staging S3
Bucket. Once all data upload is finished, successful upload must be confirmed by
PATCH request setting `state=CREATED` (otherwise upload will be considered as
timed out after pre-signed URLs expiration time).

Staging Bucket is regularly cleaned-up from old files (uploads older than 90
days and timed-out uploads).

![uploads](images/high-level-api-uploads.png)


## Dataset Versions and Patches
Dataset version represents dataset in particular version.

### MVP 1
Once dataset upload to Custom S3 Bucket is finished, new dataset version is
created by Lambda function call from lightweight Python CLI.

Upload URL received from previous step is used as dataset source for dataset
version creation request. This request will trigger dataset validation first and
if successful, dataset will be migrated to **Storage S3 Bucket**.

![versions-mvp1](images/high-level-api-versions-mvp1.png)

### Target Version
Once dataset upload to Staging or Custom S3 Bucket is finished, new dataset
version can be created by POST request to `/datasets/{id}/versions/` endpoint.

Upload URL received from previous step is used as dataset source for dataset
version creation request. This request will trigger dataset validation first and
if successful, dataset will be migrated to **Storage S3 Bucket**.

In case of subsequent need to modify already existing dataset version or dataset
metadata (for example adding some additional imagery files or updating
metadata), dataset can be updated using PATCH request method to
`/datasets/{id}/versions/` endpoint. In this case new dataset patch version is
created and dataset is modified by patch content (TODO: how to remove dataset
files using patch ?). The same data validation process as during new dataset
version creation is applied for dataset patch version creation.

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

### MVP 1
Root metadata catalog can be requested by GET request method to
`<S3-BUCKET-URL>/metadata/` endpoint.

![metadata-mvp1](images/high-level-api-metadata-mvp1.png)

### Target Version
Root metadata catalog can be requested by GET request method to `/metadata/`
endpoint.

![metadata](images/high-level-api-metadata.png)


# TODOS:
 * how to access dataset validation messages
 * send notifications to user about dataset version creation or validation
     failure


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
