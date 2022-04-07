# Installation guide

Files needed to deploy the application:

**First time installation**
* Deploy File (WAR)
* Configuration Folder (Source Code)
* JDBC Driver

**Version update**
* Deploy File (WAR)

There are two options to get the deploy file: 

* Download the source code via git & build it. 
* Download from the latest release. 

## Download & build

### Requirements 
* [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) installed.
* [Apache Maven](https://maven.apache.org/install.html) installed.
* OS user with write permissions.

### Step 1: Clone the project

`git clone https://github.com/gdmatrix/gdmatrix`

### Step 2: Build with Maven
* gdmatrix-web + apps option: `mvn -Dmaven.test.skip=true -Pgen-binaries clean install`
* gdmatrix-web without apps: `mvn -Dmaven.test.skip=true clean install`

Both options generate gdmatrix-web-x.y.war in the `gdmatrix-web/target`, needed to deploy the project. 

## Download release files

Two releases are created annually and published in the [releases section](https://github.com/gdmatrix/gdmatrix/releases). Source code and deploy file can be downloaded as an alternative to build the source code explained in the previous section.

We will unzip the source code to a folder that we will refer to as [SRC_PATH] in this guide.

## Configuration

In a first installation from scratch, where there is no data yet, no tables in DB and no previous configuration files, some additional steps are required. 

Otherwise, if you want to make a version update, you can skip directly to the deployment section.

### Step 1: Move configuration folder

In the [SRC_PATH] folder it will find the “conf” folder containing several configuration files. 

It is important to keep the settings inmutable in the following version updates, so we will move this folder to a place outside the project tree as "etc/matrix/conf" or similar. This folder will be [CONF_PATH].

### Step 2: JDBC Driver

Get the JDBC driver of the corresponding DBMS used.

Place the jdbc driver jar in the `tomcat/lib` folder.

### Step 3: DB connection configuration

Create the resource `jdbc/matrix` and `jdbc/genesys5` that point to the database schemas of the ri and g5 modules respectively.

`<Resource name="jdbc/matrix" auth = "Container" type="javax.sql.DataSource" driverClassName="[driver_class]" url="[dburl]" username="[dbusername]" password="[dbpassword] "… />`

`<Resource name="jdbc/genesys5" auth="Container" type="javax.sql.DataSource "driverClassName="[driver_class]" url=" [dburl]" username="[dbusername]" password="[dbpassword]" />`

### Step 4: Override configuration properties

Using ROOT.xml you can redefine web.xml properties with the following syntax:

`<Parameter name="PROPERTY_NAME" value="PROPERTY_VALUE" override="false" />`

A good example is the “matrix.config.dir” property to indicate the path to the [CONF_PATH], which would indicate as follows:

`<Parameter name="matrix.config.dir" value="[CONF_PATH]" override=" false"/>`

It is highly advisable not to change the web.xml and to do this in ROOT.xml to ease version updates.

The next step is to override several properties following this syntax. For simplicity, only the name and value of each property is annotated:

**Administrator user settings**
* adminCredentials.userId: Username
* adminCredentials.password: Password

**Enable table auto generation**
* enableDDLGeneration: true

It is recommended to disable the property once the database has been generated.

**Disabling LDAP**
* org.santfeliu.security.service.SecurityManager.ldap.enabled: false

If no user directory is active, disable it.

**WSDirectory URL and ports**
* wsdirectory.url: http[s]://[HOST]:[PORT]/wsdirectory 
* org.santfeliu.web.defaultPort: Port number

**ContentStore configuration**
* org.santfeliu.doc.service.DocumentManager.contentStore: Full name of the class that implements the ContentStore 

ANSI standard database store:
`org.santfeliu.doc.store.cnt.jdbc.JdbcContentStore`

Oracle database store: 
`org.santfeliu.doc.store.cnt.jdbc.ora.OracleContentStore`

File system store with SSH access.
`org.santfeliu.doc.store.cnt.ssh.SSHFileContentStore`

**Oracle optimizations**
org.santfeliu.doc.service.DocumentManager.findDocumentsQueryBuilder: org.santfeliu.doc.store.docjpa.OraFindDocumentsQueryBuilder 
org.santfeliu.cases.service.CaseManager.findCasesQueryBuilder: org.santfeliu.cases.service.OraFindCasesQueryBuilder

## Deploy

If the project is already configured, the next thing to do is to deploy the WAR file.

### Step 1: Create a web folder

It is recommended to create a web folder for each version installed and not overwrite files from previous versions. 

This folder can be named by incorporating the version and revision number (web-xy-Rvvv), keeping the web folders from previous versions. This way it can easily pull back a version if needed.

The folder created will be [WEB_PATH].

### Step 2: Deploy the WAR to the web folder.

Take the gdmatrix-web-x.y.war file and unzip it inside [WEB_PATH].

### Step 3: Point to the ROOT.xml docBase in the new web folder

`<Context docBase="[WEB_PATH]" path="">
…
</Context>`

### Step 4: Add changes to the new version.

If the new version incorporates changes to the configuration files or ROOT.xml settings, it will be indicated in the release notes. In this case, follow the instructions given there.

### ANT folder deployment
If it’s needed to run ANT scheduled tasks with the job module or any external scheduled task manager, it’s needed to put the gdmatrix libraries, as well as their dependencies, into a separate project folder [ANT_PATH].

All these files can be obtained from the build with the “gen-binary” profile. It generates a zip in [GDMATRIX_SRC_PATH] /gdmatrix-ant/target name gdmatrix-ant-xy-deploy.zip.

Unzip this zip in the [ANT_PATH] folder and create the environment variable "antDir" with the [ANT_PATH] folder as value.

## Module configuration 

Coming soon ...