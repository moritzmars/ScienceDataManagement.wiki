### System requirements
 
* Apache Tomcat/8.0.17
* Java 8.0 (jre1.8.0_31/ jdk1.8.0_31)
* My SQL 5.6.21

### Installation guide

**1. Preparation**

Get the file "Installationspaket_sciencepapermanager_Release_1.0.zip" from the repository. Extract the file on your target system. 

The extractes file contains the following files: 

(0) CreateStructure.sql: Creates the sql structure. 
(1) CreateData.sql: Creates the data. 
ScientificPaperManager.war: Creates the web application. 

**1. Database** 


* Execute the script „(0) CreateStructure.sql“ on your database server. The script creates a schema with the name „sciencedatamanagement“ and all required tables. 

* Please check after the execution, whether there is a error message in your sql console and whether the  „sciencedatamanagement“ database is successfully created. 

* Execute the script (1) CreateData.sql“ on your database server. The script creates the required data. 

* Please check after the execution, whether there is a error message in your sql console and whether the  „sciencedatamanagement“ database is successfully created. 
