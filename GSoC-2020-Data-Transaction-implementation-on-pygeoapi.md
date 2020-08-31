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

<p align="center">
<img src="https://docs.pygeoapi.io/en/stable/_images/how-pygeoapi-works.png" height=30% width=30%>
</p>

**OGC API - Features** provides **API building blocks to create, modify and query features on the Web**. It is comprised of multiple parts, each of them is a separate standard. 

Motivation: 
--------------------------------
--------------------------------
The project focuses on **Implementing support for Simple Transactions in pygeoapi**. Simple Transactions means transactions on a single data item (feature). This makes pygeoapi  **a complete CRUD (Create-Read-Update-Delete) solution for features in the web**.


### pygeoapi before GSoC 2020:


   [`OGC API - Features`](https://www.ogc.org/standards/ogcapi-features): Reference Implementation - `Part 1 : Core`, `Part 2 : CRS by Reference`

   [`OGC API - Processes`](https://github.com/opengeospatial/wps-rest-binding): Implementing

   [`SpatioTemporal Asset Catalog`](https://stacspec.org): Implementing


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


### Future Opportunities: 

Currently, transactions have been implemented in 4 of the data providers which come out of the box with pygeoapi - GeoJSON, CSV, Postgres, SQLite. This can be extended to other data providers like Elasticsearch.

### Working and Example: 
A tutorial on how to perform transactions query the endpoint. [Example](https://github.com/AdityaChondke/MapMint4ME/wiki/Example-of-AR-support-on-MapMint4ME)

### Link to Repository:
#### [pygeoapi](https://github.com/alex-mathew/pygeoapi)
### User documentation for transactions
#### [Enabling transactions for a data provider](https://pygeoapi-data-transaction.readthedocs.io/en/data-transaction-gsoc-3/configuration.html#data-transactions)
#### [Sample requests for data transactions](https://pygeoapi-data-transaction.readthedocs.io/en/data-transaction-gsoc-3/data-transactions.html)
####
### Link to Project's OSGeo Wiki-page
#### [Wiki-Page Link](https://wiki.osgeo.org/wiki/GSoC_2020_Data_transaction_implementation_on_pygeoapi)
### Pull Requests:
#### [OpenAPI doc proposal and generation from pygeoapi config file]()
#### [Addition of transaction endpoints in Flask and Starlette, Addition of transactional support in Core API, Implementation of transactions in GeoJSON and CSV providers]()
#### [Implementation of transactions in Postgres and SQLite providers]()

### Other Important Links:

#### [GitHub Wiki page]()