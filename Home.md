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

## Installation guide

Files needed to deploy the application:

**First time installation**
* Deploy File (WAR)
* Configuration Folder (Source Code)
* JDBC Driver

**Version update**
* Deploy File (WAR)

There are two options to get the deploy file: 

* Download the source code via git, build it and generate the WAR. 
* Download the latest release. 

## Download & build

### Requirements 
* [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) installed.
* [Apache Maven](https://maven.apache.org/install.html) installed.
* OS user with write permissions.

**Step 1: Clone the project**
`git clone https://github.com/gdmatrix/gdmatrix`

**Step 2: Build with Maven**
* gdmatrix-web build option: `mvn -Dmaven.test.skip=true clean install`
* gdmatrix-web + apps option: `mvn -Dmaven.test.skip=true -Pgen-binaries clean install`

Both options generate gdmatrix-web-x.y.war in the `gdmatrix-web/target`, needed to deploy the project. 

## Download release files.

Two releases are created annually and published in the [releases section](https://github.com/gdmatrix/gdmatrix/releases). Source code and deploy file can be downloaded as an alternative to build the source code explained in the previous section.

We will unzip the source code to a folder that we will refer to as [SRC_PATH] in this guide.

## Configuration

In a first installation from scratch, where there is no data yet, no tables in DB and no previous configuration files, some additional steps are required. 

Otherwise, if you want to make a version update, you can skip directly to the deployment section.

**Step 1: Move configuration folder**

In the [SRC_PATH] folder it will find the “conf” folder containing several configuration files. 

It is important to keep the settings inmutable in the following version updates, so we will move this folder to a place outside the project tree as "etc/matrix/conf" or similar. This folder will be [CONF_PATH].

**Step 2: JDBC Driver**

Get the JDBC driver of the corresponding DBMS used.

Place the jdbc driver jar in the `tomcat/lib` folder.

**Step 3: DB connection configuration**

Create the resource `jdbc/matrix` and `jdbc/genesys5` that point to the database schemas of the ri and g5 modules respectively.
`<Resource name="jdbc/matrix" auth = "Container" type="javax.sql.DataSource" driverClassName="[driver_class]" url="[dburl]" username="[dbusername]" password="[dbpassword] "… />`
`<Resource name="jdbc/genesys5" auth="Container" type="javax.sql.DataSource "driverClassName="[driver_class]" url=" [dburl]" username="[dbusername]" password="[dbpassword]" />`

**Step 4: Override configuration properties.**
Using ROOT.xml you can redefine web.xml properties with the following syntax:

`<Parameter name="PROPERTY_NAME" value="PROPERTY_VALUE" override="false" />`

A good example is the “matrix.config.dir” property to indicate the path to the [CONF_PATH], which would indicate as follows:

`<Parameter name="matrix.config.dir" value="[CONF_PATH]" override=" false"/>`

It is highly advisable not to change the web.xml and to do this in ROOT.xml to ease version updates.

The next step is to override several properties following this syntax. For simplicity, only the name and value of each property is annotated:

_Administrator user settings_
* adminCredentials.userId: Username
* adminCredentials.password: Password

_Enable table auto generation_ 
* enableDDLGeneration: true

It is recommended to disable the property once the database has been generated.

_Disabling LDAP_ 
* org.santfeliu.security.service.SecurityManager.ldap.enabled: false

If no user directory is active, disable it.

_WSDirectory URL and ports_
* wsdirectory.url: http[s]://[HOST]:[PORT]/wsdirectory 
* org.santfeliu.web.defaultPort: Port number

_ContentStore configuration_
* org.santfeliu.doc.service.DocumentManager.contentStore: Full name of the class that implements the ContentStore 

ANSI standard database store:
`org.santfeliu.doc.store.cnt.jdbc.JdbcContentStore`

Oracle database store: 
`org.santfeliu.doc.store.cnt.jdbc.ora.OracleContentStore`

File system store with SSH access.
`org.santfeliu.doc.store.cnt.ssh.SSHFileContentStore`

_Oracle optimizations_
org.santfeliu.doc.service.DocumentManager.findDocumentsQueryBuilder: org.santfeliu.doc.store.docjpa.OraFindDocumentsQueryBuilder 
org.santfeliu.cases.service.CaseManager.findCasesQueryBuilder: org.santfeliu.cases.service.OraFindCasesQueryBuilder

## Deploy

If the project is already configured, the next thing to do is to deploy the WAR file.

**Step 1: Create a web folder**

It is recommended to create a web folder for each version installed and not overwrite files from previous versions. 

This folder can be named by incorporating the version and revision number (web-xy-Rvvv), keeping the web folders from previous versions. This way it can easily pull back a version if needed.

The folder created will be [WEB_PATH].

**Step 2: Deploy the WAR to the web folder.**

Take the gdmatrix-web-x.y.war file and unzip it inside [WEB_PATH].

**Step 3: Point to the ROOT.xml docBase in the new web folder**

`<Context docBase="[WEB_PATH]" path="">`
`…`
`</Context>`

**Step 4: Add changes to the new version.**

If the new version incorporates changes to the configuration files or ROOT.xml settings, it will be indicated in the release notes. In this case, follow the instructions given there.

### ANT folder deployment
If it’s needed to run ANT scheduled tasks with the job module or any external scheduled task manager, it’s needed to put the gdmatrix libraries, as well as their dependencies, into a separate project folder [ANT_PATH].

All these files can be obtained from the build with the “gen-binary” profile. It generates a zip in [GDMATRIX_SRC_PATH] /gdmatrix-ant/target name gdmatrix-ant-xy-deploy.zip.

Unzip this zip in the [ANT_PATH] folder and create the environment variable "antDir" with the [ANT_PATH] folder as value.

### Module configuration 

Coming soon ...
