## Purpose of this document

This manual describes the installation of Web Flow including setting up the environment. The manual assumes installation on a Linux system, however installation on other OSes contains similar steps.

### Create required user and group

Create group "tomcat" and user "tomcat":

`$ groupadd tomcat`

`$ useradd -s /bin/false -g tomcat -d /opt/tomcat tomcat`

`$ chmod 775 tomcat`

Optionally, add your user to the "tomcat" group:

`$ usermod -a -G tomcat ext_johndoe`


### Install Bouncy Castle

In order to function correctly, PowerAuth 2.0 requires Bouncy Castle to be available. While Wildfly already comes with own BC version, Tomcat requires BC to be installed system-wide.

Installation of Bouncy Castle is done in two steps:
* Add the Bouncy Castle provider jar to the $JAVA_HOME/jre/lib/ext directory
* Create a Bouncy Castle provider entry in the $JAVA_HOME/jre/lib/security/java.security file

The entry to java.security will look something like the following:

`security.provider.N=org.bouncycastle.jce.provider.BouncyCastleProvider`

Replace N with the order of precedence you would like to give Bouncy Castle in comparison to the other providers in the file. Recommended would be the last entry in the list - N being the highest number in the list. Warning: Configuring Bouncy Castle as the first provider (security.provider.1) may cause JVM errors.

You can get the Bouncy Castle provider here:
https://mvnrepository.com/artifact/org.bouncycastle/bcprov-jdk15on

### Install Tomcat

Unzip Tomcat 8.5.14 to "/opt/tomcat" folder. You can download Tomcat here:

[https://tomcat.apache.org/download-80.cgi](https://tomcat.apache.org/download-80.cgi)

Change owner of the files to "tomcat" user:

`sudo chown -R tomcat:tomcat /opt/tomcat/`

### Customize application

Create folder "/opt/ext-resources".

Change owner of the "/opt/ext-resources" to "tomcat:tomcat":

`$ sudo chown -R tomcat:tomcat /opt/ext-resources/`

`$ sudo chmod -R 775 /opt/ext-resources/`

`$ sudo chmod -R -x+X /opt/ext-resources/`

Copy all resources which you want to modify into this folder. See resources in projects powerauth-webauth and powerauth-webauth-i18n which contain original resources which can be modified for the concrete installation.

### Add required libraries

#### Oracle:
Copy "ojdbc6.jar" to "/opt/tomcat/lib" folder, so that the Oracle DB connector is on classpath. You can get the required JAR here:

https://mvnrepository.com/artifact/oracle/ojdbc6/11.2.0.3

#### MySQL:

Copy "mysql-connector-java-6.0.6.jar" to "/opt/tomtact/lib" folder, so that the MySQL DB connector is on classpath. You can get the required JAR here:

http://central.maven.org/maven2/mysql/mysql-connector-java/6.0.6

#### Other databases

Find the JDBC client driver for the database and install it using similar steps as the steps above.

### Fix address configurations on Tomcat

Edit "/opt/tomcat/conf/server.xml" so that the HTTP connector has the correct address:

`<Connector port="8080" protocol="HTTP/1.1" address="10.x.x.x" connectionTimeout="20000" redirectPort="8443" />`

### Create database schema

* Create a new database or reuse an existing PowerAuth 2.0 database.
* Run the [create_schema.sql](https://github.com/lime-company/lime-security-powerauth-webauth/blob/master/powerauth-webauth-docs/sql/mysql/create_schema.sql) script to create tables.
* Run the [initial_data.sql](https://github.com/lime-company/lime-security-powerauth-webauth/blob/master/powerauth-webauth-docs/sql/mysql/initial_data) script to load initial data.

### Copy and update application configurations

Copy XML files from "configurations.zip" file to "/opt/tomcat/conf/Catalina/localhost". Then, update configurations in the files to reflect expected values.

For example, modify addresses in XML files, so that the addresses and database properties are correct. Make sure to use absolute URL, not reference to `localhost`, for example:

`<Parameter name="powerauth.credentials.service.url" value="http://10.x.x.x:8080/powerauth-credential-server-sample"/>`

`<Parameter name="powerauth.nextstep.service.url" value="http://10.x.x.x:8080/powerauth-nextstep"/>`

### Copy applications

Create war artifacts using steps described in [Compilation, Packaging and Deployment](https://github.com/lime-company/lime-security-powerauth-webauth/wiki/Compilation,-Packaging-and-Deployment) and copy them into /opt/tomcat/webapps.

### Starting Tomcat

Start Tomcat service as the "tomcat" user:

`$ sudo -u tomcat sh /opt/tomcat/bin/catalina.sh start`

### Launching Tomcat in debug mode

Start Tomcat with following command:

`$ JPDA_OPTS="-agentlib:jdwp=transport=dt_socket,address=9002,server=y,suspend=n" sh /opt/tomcat/bin/catalina.sh jpda start`

### Observing Tomcat logs

To observe tomcat logs interactively, use following command:

`$ tail -f -n200 /opt/tomcat/logs/catalina.out`
