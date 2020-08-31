# Simple Data Transactions in pygeoapi

<p align="left">
<img src="https://docs.pygeoapi.io/en/stable/_images/pygeoapi-logo.png" width="280" height="80" >
</p>

## Google Summer of Code 2020

* Author   - [Alex Mathew](https://wiki.osgeo.org/wiki/User:Alex-mathew)
* Mentor 1 - Jorge de Jesus
* Mentor 2 - Francesco Bartoli
* Organization - [OSGeo](http://www.osgeo.org/)
* Developer Community - [pygeoapi](http://pygeoapi.io/)

Abstract
--------------------------------
--------------------------------
**pygeoapi** is a python server implementation of **OGC RESTful API standards**. The main features of pygeoapi that makes it an attractive choice for implementation of OGC web services include:
* Certified OGC Compliant and Reference Implementation for **OGC API - Features** and additionally implements **OGC API - Processes** and **SpatioTemporal Asset Library**
* Availability of data provider plugins for CSV/GeoJSON, GDAL/OGR, Elasticsearch, PostgreSQL/PostGIS, SQLite/GPKG out of the box 
* Developer friendly - OpenAPI doc for web service specification
* Supports JSON, GeoJSON, HTML and CSV output formats and data filtering by spatial, temporal or attribute queries
* Follows simple YAML configuration and easy to deploy: via UbuntuGIS or the official Docker image
* Robust plugin framework makes it flexible to build custom data connections, formats, and processes
* Can support any Python web framework (included are Flask [default], Starlette)

**OGC API - Features** provides **API building blocks to create, modify and query features on the Web**. It is comprised of multiple parts, each of them is a separate standard. This project aims to implement an extension of OGC API - Features in pygeoapi.

Motivation: 
--------------------------------
--------------------------------
The project focuses on **Implementing support for Simple Transactions in pygeoapi**. Simple Transactions means transactions on a single data item (feature). This makes pygeoapi  **a complete CRUD (Create-Read-Update-Delete) solution for features in the web**.


### pygeoapi before GSoC 2020:


   [`OGC API - Features`](https://www.ogc.org/standards/ogcapi-features): Reference Implementation - `Part 1 : Core`, `Part 2 : CRS by Reference`

   [`OGC API - Processes`](https://github.com/opengeospatial/wps-rest-binding): Implementing

   [`SpatioTemporal Asset Catalog`](https://stacspec.org): Implementing


From users perspective:<be>
<img src="https://docs.google.com/drawings/d/e/2PACX-1vTzCV5I5Mzjkyfxmnbd06NOLnYPNa70GGsbADCyWZxA6tD9Ckb0wDvHyNwyxp7AhF5b1n9LUK_tEDbe/pub?w=480&amp;h=360">

### Updates in pygeoapi during GSoC 2020:

Implemented `Part 4 : Simple Transactions` of `OGC API - Features`. This includes:


* **POST:**
Inserts a new feature item into a collection

* **PUT:**
Replaces an existing feature item in a collection

* **PATCH:**
Updates an existing feature item in a collection

* **DELETE:**
Deletes an existing feature item from a collection

From users perspective:<be>
<img src="https://docs.google.com/drawings/d/e/2PACX-1vRBNYeJlLA_4BrfNAbbf0k68PgGQpUDx-wnVB9SQAN1W9OtE77B3LRTp-OCSbZqHb73qKyHmFJ0shlu/pub?w=480&amp;h=360">

### Summary of Work done
* Created a sample openapi specification doc in accordance with Simple Transactions Proposal
* Generated the proposed openapi doc from pygeoapi config
* Defined REST endpoints for simple transactions (POST, PUT, PATCH, DELETE) in Flask and Starlette
* Updated pygeoapi core API to handle feature transactions
* Implemented simple transactions in schemaless data providers - GeoJSON, CSV
* Implemented simple transactions in schemaful data providers - PostgreSQL, SQLite

### What is left to implement:
There is a bug left unfixed in transaction implementation for the SQLite provider. The geometry from POST payload is not getting loaded into SQLite table.

### Future Opportunities: 
Currently, transactions have been implemented in 4 of the data providers which come out of the box with pygeoapi - GeoJSON, CSV, Postgres, SQLite. This can be extended to other data providers like Elasticsearch.

### Working and Example: 
Here are some sample queries for data transactions on test data available in pygeoapi:
<br>
<img src="https://user-images.githubusercontent.com/35272003/91095878-aeb94f00-e67a-11ea-83ff-414c89bcd864.png">
<img src="https://user-images.githubusercontent.com/35272003/91095887-b24cd600-e67a-11ea-9d4d-f18ee480a59b.png" >
<img src="https://user-images.githubusercontent.com/35272003/91095897-b678f380-e67a-11ea-9323-f9bc99dea886.png" >
<img src="https://user-images.githubusercontent.com/35272003/91095903-ba0c7a80-e67a-11ea-9336-988d5ec5cb6f.png" >


### Link to Repository:
#### [pygeoapi](https://github.com/alex-mathew/pygeoapi)
### User documentation for transactions extension
#### [Enabling transactions for a data provider](https://pygeoapi-data-transaction.readthedocs.io/en/data-transaction-gsoc-3/configuration.html#data-transactions)
#### [Simple Data Transactions](https://pygeoapi-data-transaction.readthedocs.io/en/data-transaction-gsoc-3/data-transactions.html)
####
### Link to Project's OSGeo Wiki-page
#### [Wiki-Page Link](https://wiki.osgeo.org/wiki/GSoC_2020_Data_transaction_implementation_on_pygeoapi)
### Pull Requests:
#### [OpenAPI doc proposal and generation from pygeoapi config file](https://github.com/geopython/pygeoapi/pull/483)
#### [Addition of transaction endpoints in Flask and Starlette, Addition of transactional support in Core API, Implementation of transactions in GeoJSON and CSV providers](https://github.com/geopython/pygeoapi/pull/518)
#### [Implementation of transactions in Postgres and SQLite providers](https://github.com/geopython/pygeoapi/pull/524)

### Other Important Links:

#### [GitHub Wiki page](https://github.com/alex-mathew/pygeoapi/wiki/Final-Report-GSoC-2020)