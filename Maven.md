### Maven Eclipse Web Development
* need to know spring mvc
* need to know how to apply the connection pool
* need to know how to use maven in the eclipse
* setup in command prompt
* add mssql jar to the self repo
* need to know how to setup JNDI resources in the servers

### Local Development Environment Setup
* Prepare Eclipse for Maven
  * Install springsource-tool-suite to Eclipse, or
  * Download the all-in-one internal installation or get it from another colleague.
* (Optional but recommended) Install Maven to your machine.

### Maven's Central Repository
https://repo.maven.apache.org/maven2

### Internal repository

Includes artifacts not available in the Central Maven Repository:

CrystalReports Java runtime libraries

https://archive.sap.com/documents/docs/DOC-29757

Oracle JDBC driver

http://www.oracle.com/technetwork/apps-tech/jdbc-112010-090769.html

MS SQL Server JDBC driver (Type 4)

https://docs.microsoft.com/en-us/sql/connect/jdbc/microsoft-jdbc-driver-for-sql-server?view=sql-server-2017

Download site for v4.2: https://www.microsoft.com/en-us/download/details.aspx?id=54671

JT400 - IBM Toolbox for Java, which includes the JDBC driver to access CAPSIL data

https://www-03.ibm.com/systems/power/software/i/toolbox/

### Maven

The instructions below are quick-start guides to building sources with Maven. You may refer to the following for details on the Maven command:

https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html

https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html

### Build from Command Line

`mvn clean package`

Skip Test
`-Dmaven.test.skip=true`

