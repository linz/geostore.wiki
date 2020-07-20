# Architecture Proposal (WIP)

_NOTE: This document will be migrated to Confluence once ready for public view._


## Key Concepts
* all dataset types will be stored in S3 as one or multiple files (under dataset
  ID prefix). TIFF files for raster data, Geopackage SQLITE DB for vector data
  or as Pointcloud file format
* proposed user interfaces are: API, Python CLI using API, QGIS client using API


![architecture](images/high-level-architecture.png)
