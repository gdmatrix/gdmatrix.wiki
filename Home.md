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

## Download & build

`git clone https://github.com/gdmatrix/gdmatrix`

`mvn -Dmaven.test.skip=true -Pgen-binaries clean install`

The build process generates a war file in `gdmatrix-web/target`

## Quick installation guide

Coming soon...

## Configuration

### Matrix base path

The war file can be deployed in Tomcat webapps folder or in another folder out of Tomcat hierarchy like /opt in linux systems.

Once deployed the WAR, its path must be referenced in application context file (ROOT.xml) as <Context> docBase:

`<Context docBase="[MATRIX_BASE_PATH]" path="">...</Context>`

### Matrix configuration path

One of the folders into the Matrix installation path is the [conf](https://github.com/gdmatrix/gdmatrix/tree/master/conf) folder. It contains several gdmatrix configuration files. Usually its files are configured once and no need to be modified very often. For that reason it is preferable to move it outside the Matrix path to keep the same configuration for later version installations. A common location to be moved is the /etc folder. This location has to be referenced from the application context file with “matrix.config.dir”.

`<Parameter name="matrix.config.dir" value="[MATRIX_CONF_PATH]" override="false" />`

The most relevant files located into the Matrix conifiguration folder are:

**Web services and modules**

* sun-jaxws.xml: Provides the endpoints details like endpoint name, implementation class and URL pattern. Endpoints not needed in an installation should be removed from this file.

* wsdirectory: Provides the relationship between entities of each endpoint. In installations with more than one module implementation it may be needed to identify entities of one implementation from another through a prefix. This prefix is optionally specified with the "prefix" attribute. Endpoints not needed in an installation should be removed from wsdirectory.xml

**Logging files**

* log_svc.properties: Provides the configuration of web services message logs.

* log_web.properties: Provides the configuration of web application message logs.

A location where the log files will be written should be provided in both files. 

**DROID and documents related configuration**

* container-signature-yyyymmdd.xml.

* DROID_SignatureFile_VNNN.xml.

Both files are used by [DROID (Digital Record Object Identifier) library](https://github.com/digital-preservation/droid) to identify document formats and signatures. It may be downloaded manually from the [UK National archives website](https://www.nationalarchives.gov.uk/aboutapps/pronom/droid-signature-files.htm) or activate the automatic download in Tomcat startup (Coming soon...). It's recommended to update these files periodically.

* mimetypesmap.properties: It contains a mapping of mimetypes with file extensions and is complementary to DROID format identification. Actually it is only needed when DROID fails an identification. If it happens when Droid files are up to date must be added the problematic mapping into this file.

**Certificates folder**

Application certificates must be placed into conf folder, usually into another folder grouping all certificates, for example /[MATRIX_CONF_PATH]/certificates folder. These certificates are needed by web application and referenced from web.xml or ROOT.xml.

Secure server certificates used to configure HTTPS secure ports can be placed into tomcat folders and referenced from server.xml connectors.

### The application context file (ROOT.xml)

**Database connections** must be configured as context resources:

`<Resource name="jdbc/matrix" auth="Container" type="javax.sql.DataSource" `  
  `driverClassName="[driver_class]" url="[dburl]" username="[dbusername]" password="[dbpassword]" `  
  `maxActive="10" maxIdle="5" maxWait="-1" />`

An **administrator username and password** must be provided for initial configurations. It should be changed after configuration:

`<Parameter name="adminCredentials.userId" value="[username]" override="false" />`  
`<Parameter name="adminCredentials.password" value="[password]" override="false" />`

**Enable database schema generation**

`<Parameter name="enableDDLGeneration" value="true" override="false" />`

With this parameter enabled, the database tables will be created/updated automatically and minimal data will be stored to allow to starting gdmatrix web administration.

**Disable LDAP**

`<Parameter name="org.santfeliu.security.service.SecurityManager.ldap.enabled" value="false" override="false" /> ` 

**Enable LDAP**

`<Parameter name="org.santfeliu.security.service.SecurityManager.ldap.enabled" value="false" override="false" />`  
`<Parameter name="org.santfeliu.security.service.SecurityManager.ldap.url" value="[LDAP_URL]" override="false" />`  
`<Parameter name="org.santfeliu.security.service.SecurityManager.ldap.adminUserId" value="[LDAP_USER]" override="false" />`  
`<Parameter name="org.santfeliu.security.service.SecurityManager.ldap.adminPassword" value="[LDAP_PASSWORD]" override="false" /> `

### server.xml

Coming soon...
