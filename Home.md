# GDMatrix

## Introduction
GDMatrix is a modular document management system that provides an integrated set of services and applications designed to meet the requirements of public administrations.

It has a highly customizable web user interface based on [JSF](https://jakarta.ee/specifications/faces/) and all its functionality is exposed through a web service API to facilitate the integration with other systems.

## Features
* Definition of custom object types amb their metadata through the dictionary module.
* Inheritance of metadata between object types.
* Stores all document data (content and properties) into a relational database.
* Independent of database vendor because data persistence is implemented with [JPA](https://www.eclipse.org/eclipselink/).
* Search for documents by their content (for Oracle databases)
* Automatic document format identification through the [DROID](https://www.nationalarchives.gov.uk/information-management/manage-information/preserving-digital-records/droid/) library.
* Multiple historical schemes of document classification.
* Advanced policy management module that allows the transfer and re-signing of documents.
* Workflow module with a web user interface.
* Suport for XAdES and PAdES signatures.
* Web content management module based on [JSF](https://jakarta.ee/specifications/faces/) technology for the creation of web sites.
* Multi technology reporting module (JasperReports, TemplateReports, etc.).
* Modular design: module interfaces are designed to admit multiple implementations.
* Web service interface for all modules implemented with [JAX-WS](https://javaee.github.io/metro-jax-ws/).
* Multi-platform: supported on all platforms where Java 8 is available.
* GDMatrix IDE desktop application for developing workflows, forms, scripts, reports and batch tasks.
* GDMatrix Client desktop application for document editing, signing and scanning.
* Open source: offered with EUPL1.1 and LGPLv3 licences.

## Architecture

![GDMatrix architecture](https://www.santfeliu.cat/documents/3786825/gdmatrix_arch.png)

### General principles
* GDMatrix offers a new way to access information, which is standard, comprehensive, technology-neutral, and independent of the underlying infrastructure.
* The GDMatrix modules are based on a conceptual model (entities) and not on a physical model (tables).
* These modules are designed to be independent of each other. When a module claims data from another, it has to do so through its web service interface.  
* All entities in a module are identified by a globalId that is represented by a string. The internal format of this globalId is dependant of the module implementation.

### Module organization

#### Base modules
* [security](https://www.santfeliu.cat/wsdoc/security.html) : users and roles
* [kernel](https://www.santfeliu.cat/wsdoc/kernel.html): person and addreces
* [dic](https://www.santfeliu.cat/wsdoc/dic.html): dictionary of objects
* [workflow](https://www.santfeliu.cat/wsdoc/security.html): workflows

#### Document management modules
* [doc](https://www.santfeliu.cat/wsdoc/doc.html): documents
* [cases](https://www.santfeliu.cat/wsdoc/cases.html): files (case files)
* [classif](https://www.santfeliu.cat/wsdoc/classif.html) : classification schemes
* [policy](https://www.santfeliu.cat/wsdoc/policy.html): document/case management policies
* [signature](https://www.santfeliu.cat/wsdoc/policy.html): digital signature generation and validation

#### Web management modules
* [cms](https://www.santfeliu.cat/wsdoc/cms.html): web structure
* [agenda](https://www.santfeliu.cat/wsdoc/agenda.html) : agenda events
* [news](https://www.santfeliu.cat/wsdoc/news.html) : news
* [forum](https://www.santfeliu.cat/wsdoc/forum.html): forums
* [feed](https://www.santfeliu.cat/wsdoc/feed.html): feeds

#### Data processing and analytics modules
* [report](https://www.santfeliu.cat/wsdoc/report.html): reporting
* [job](https://www.santfeliu.cat/wsdoc/job.html) : batch jobs
* [sql](https://www.santfeliu.cat/wsdoc/sql.html): direct database access

## Conceptual model
The GDMatrix conceptual model is inspired by the MoReq2 specification.

![Conceptual model](https://www.santfeliu.cat/documents/3799811/model.png)

## Applications
* [GDMatrix web](GDMatrix-web)
* [GDMatrix IDE](GDMatrix-IDE)
* [GDMatrix Client](GDMatrix-client)

## System requirements

* A server with 4Gb+ RAM that supports Java version 8 (Windows, Linux or Mac)
* A relational database with a JDBC driver (Oracle, Postgres).
* Apache tomcat 8+ (or other J2EE web container that supports the servlet specification 3.1+) 

## Releases

Since 2021, two versions are released each year. The first one (YY.1) on April and the second one (YY.2) on October.

[Releases page](https://github.com/gdmatrix/gdmatrix/releases)

## Installation

`git clone https://github.com/gdmatrix/gdmatrix`

`mvn -Dmaven.test.skip=true -Pgen-binaries clean install`

The build process generates a war file in `gdmatrix-web/target`

## Configuration

TODO...
