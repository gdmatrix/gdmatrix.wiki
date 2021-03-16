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
* Modular design: each module may admit multiple implementations.
* Web service interface for all modules implemented with [JAX-WS](https://javaee.github.io/metro-jax-ws/).
* Multi-platform: supported on all platforms where Java 8 is available.
* GDMatrix IDE desktop application for developing workflows, forms, scripts, reports and batch tasks.
* GDMatrix Client desktop application for document editing, signing and scanning.
* Open source: offered with EUPL1.1 and LGPLv3 licences.

## Architecture

![GDMatrix architecture](http://www.santfeliu.cat/documents/3786825/gdmatrix_arch.png)

**Base modules:**
* security : users and roles
* kernel: person and addreces
* dic: dictionary of objects
* workflow: workflows

**Document management modules:**
* doc: documents
* cases: files (case files)
* classif : classification schemes
* policy: document/case management policies
* signature: digital signature generation and validation

**Web management modules:**
* cms: web structure
* agenda : agenda events
* news : news
* forum: forums

**Data processing and analytics modules:**
* reports: reporting
* job : batch jobs
* sql: direct database access


## Data model

## System requirements

* A server with 4Gb+ RAM that supports Java version 8 (Windows, Linux or Mac)
* A relational database with a JDBC driver (Oracle, Postgres).
* Apache tomcat 8+ (or other J2EE web container that supports the servlet specification 3.1+) 

## Installation

`git clone https://github.com/gdmatrix/gdmatrix`

`mvn -Dmaven.test.skip=true -Pgen-binaries clean install`

The build process generates a war file in `gdmatrix-web/target`

## Configuration
