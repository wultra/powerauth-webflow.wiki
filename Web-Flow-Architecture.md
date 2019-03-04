***
**PowerAuth Web Flow documentation has been moved to: https://developers.wultra.com/docs/current/powerauth-webflow/Web-Flow-Architecture**

**Please use the new developer portal to access documentation.**
***

Web Flow architecture diagram:

![Web Flow Architecture](https://raw.githubusercontent.com/wiki/lime-company/powerauth-webflow/img/Web_Flow_Architecture.png)

[Web Flow Architecture diagram in higher resolution](https://raw.githubusercontent.com/wiki/lime-company/powerauth-webflow/img/Web_Flow_Architecture.png)

The Web Flow application consists of following components:
* **PowerAuth Web Flow** - a public internet facing web application which provides authentication and authorization services to secure target web application, the user interacts with this application using web browser
* **Next Step Server** - an internally deployed application which handles logic of resolving the next authentication/authorization step for Web Flow
* **Data Adapter** - an internally deployed application which handles user authentication, provides access to user profile from client backend systems (marked as User Identity Storage on the diagram), triggers delivery of SMS messages and notifies backend systems about operation changes
* **Mobile Token** - mobile application deployed on user device (iOS or Android), the user interacts with this application during the PowerAuth mobile token authorization step
* **PowerAuth Server** - an internally deployed application which serves as a backend providing security services for Web Flow (activation management, signature verification, token verification, etc.)
* **PowerAuth Push Server** - an internally deployed application which handles push message notifications to mobile clients (iOS or Android) for authorization of operations on user mobile devices
* **PowerAuth Admin** - an internally deployed application which is used to administer PowerAuth server
