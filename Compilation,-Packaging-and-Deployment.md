Web Flow uses Maven for compilation and packaging. Java 8 or higher should be used to compile Web Flow.

Web Flow can be deployed to any Java web container (such as Tomcat) using war artifacts produced during compilation.

## Dependencies

In order to build Web Flow using Maven, following PowerAuth dependencies need to be satisfied:

* [powerauth-restful-security-spring](https://github.com/lime-company/powerauth-restful-integration/tree/master/powerauth-restful-security-spring)
* [rest-model-base](https://github.com/lime-company/powerauth-restful-integration/tree/master/powerauth-restful-model)
* [powerauth-push-client](https://github.com/lime-company/powerauth-push-server/tree/master/powerauth-push-client)
* [lime-java-core](https://github.com/lime-company/lime-java-core)

These projects should be installed into local Maven repository using the "install" goal before building Web Flow.

Other dependencies are resolved automatically by Maven by downloading packages from public Maven repositories.

## Building Web Flow

Web Flow can be built using [the parent pom.xml file](https://github.com/lime-company/lime-security-powerauth-webauth/blob/master/pom.xml) of project [lime-security-powerauth-webauth](https://github.com/lime-company/lime-security-powerauth-webauth). Use the "package" goal to generate the war artifacts. The war files will be built in target subfolders of project folders. In case the compilation fails, check for missing PowerAuth dependencies to be installed.

## Database Setup

Web Flow requires an SQL database to store data. It has been tested extensively with MySQL, however it should work with any JDBC-compliant database.

Steps to set up the database for Web Flow:
* Create a new database or reuse an existing PowerAuth 2.0 database.
* Copy the JDBC driver to the lib folder of your application server.
* Configure the following datasource properties in application.properties (in Tomcat it should be stored in the lib folder):
  * spring.datasource.url=jdbc:mysql://localhost:3306/powerauth
  * spring.datasource.username=powerauth
  * spring.datasource.password=********
  * spring.datasource.driver-class-name=com.mysql.jdbc.Driver
* Run the [create_schema.sql](https://github.com/lime-company/lime-security-powerauth-webauth/blob/master/powerauth-webauth-docs/sql/mysql/create_schema.sql) script to create tables.
* Run the [initial_data.sql](https://github.com/lime-company/lime-security-powerauth-webauth/blob/master/powerauth-webauth-docs/sql/mysql/initial_data) script to load initial data.

## Deployment

Once you create a war package using steps above and set up database for Web Flow, you can deploy the war files to any Java web container, such as Tomcat or any Java EE server. You can remove the version from the war file for a nicer target URL in the container (e.g. rename powerauth-webauth-0.0.15-SNAPSHOT.war to powerauth-webauth.war). After deployment, the client application frontend should be available at http[s]://host:port/powerauth-webauth-client.

The following war files need to be deployed for a fully functional demo of Web Flow:
* powerauth-webauth.war - the main Web Flow application
* powerauth-nextstep.war - the Next Step service
* powerauth-credential-server-sample.war - a simple Credential Service for user authentication
* powerauth-webauth-client.war - demo client application

## Testing Web Flow

You can test the web flow demo application by navigating to: http://localhost:8080/powerauth-webauth-client

* Use the "Login" action to test the user authentication. The Credential Server Sample project uses "test" as password for any username.
* Use the "Payment (DEMO)" action to test payment authorization. You will need to enable POWERAUTH_TOKEN authentication method for the user who will authorize the payment (TODO add link to Next Step REST API documentation).
* Use the "Authorization" action to test operation authorization. In order to test this action you will need to create an operation and obtain its operationId (TODO add link to Next Step REST API documentation).

## Maven Profiles (Advanced)

There are following Maven profiles defined:
* **dev** - used for development in the IDE
* **prod** - used for deployment to a production environment (default profile)

Path to the pom.xml file: 

`lime-security-powerauth-webauth/powerauth-webauth/pom.xml`

## Development

During development you can start the backend and the frontend separately for easier continuous redeployment.

### Backend
To start the backend part in the IDE, simply point the IDE to run Main class:

`io.getlime.security.powerauth.app.webauth.PowerAuthWebAuthApplication`

You should see a Spring boot console in IDE log and the last message should start with "Started PowerAuthWebAuthApplication". To redeploy, trigger a build in the IDE and Maven should redeploy changes automatically.

### Frontend
To start the frontend part in the IDE, use the **deploy** phase with the "dev" Maven profile:

`mvn deploy -P dev`

Maven builds the application and stops the deployment in the moment when webpack starts watching for changes. When you make any change in JavaScript code, you should see a message from compiler and bundle.js in target folder should be redeployed automatically using the WebpackDeployPlugin (see [webpack.config.js](https://github.com/lime-company/lime-security-powerauth-webauth/blob/master/powerauth-webauth/webpack.config.js) and [webpack-deploy.js](https://github.com/lime-company/lime-security-powerauth-webauth/blob/master/powerauth-webauth/src/main/js/webpack-deploy.js)). Note that bundle.js is built in full debug mode, hence the large size of the output of the compiler. Compiled frontend code is located in target/classes/static/built/bundle.js



