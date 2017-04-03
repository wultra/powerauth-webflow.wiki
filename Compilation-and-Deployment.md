Web Auth uses Maven for compilation and packaging.

There are following Maven profiles defined:
* **dev** - used for development in the IDE
* **prod** - used for deployment to a production environment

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

## Production

To build the application for deployment to the production or any separate test environment, run the **package** phase of Maven with the "prod" Maven profile (this is the default profile so you can also omit it):

`mvn package -P prod`

The output of mvn package command is a war package located in the target folder, which you can deploy to any Java web container, such as Tomcat or any Java EE server. The package contains both backend and frontend binaries. The frontend binary size is optimised for production use. Compiled frontend code is again located in target/classes/static/built/bundle.js.




