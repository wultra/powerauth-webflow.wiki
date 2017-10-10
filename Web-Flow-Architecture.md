Web Flow architecture diagram:

![Web Flow Architecture](https://raw.githubusercontent.com/wiki/lime-company/lime-security-powerauth-webauth/img/Web_Flow_Architecture.png)

[Web Flow Architecture diagram in higher resolution](https://raw.githubusercontent.com/wiki/lime-company/lime-security-powerauth-webauth/img/Web_Flow_Architecture.png)

The Web Flow application consists of following components:
* **PowerAuth 2.0 Web Flow** - a public internet facing web application which provides web security services to other applications and handles the flow from user point of view
* **Next Step Server** - an internally deployed application which handles logic of resolving the next authentication/authorization step
* **Data Adapter** - an internally deployed application which handles user authentication, provides user profile from bank backend systems (marked as User Identity Storage), handles delivery of sms messages, etc.
* **PowerAuth 2.0 Server** - an internally deployed application which serves as a backend providing security services to Web Flow including push notifications via PowerAuth 2.0 Push Server
* **PowerAuth 2.0 Push Server** - an internally deployed application which provides push notification services to mobile clients for operation authorization on mobile devices
* **PowerAuth 2.0 Admin** - an internally deployed application which is used to manage all PowerAuth services

