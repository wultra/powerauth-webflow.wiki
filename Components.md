# Web Flow Components

Web Flow consists of following compoments:
- [Web Flow Server](#Web-Flow-Server)
- [Next Step Server](#Next-Step-Server)
- [Data Adapter](#Data-Adapter)
- [Mobile Token](#Mobile-Token)
- [PowerAuth Server](#PowerAuth-Server)
- [PowerAuth Push Server](#PowerAuth-Push-Server)
- [PowerAuth Admin](#PowerAuth-Admin)

This chapter provides an introduction to each of these components and describes the role they serve in the authentication and authorization process.

To get an overview of how these compoments are related and where they are deployed in the network infrastructure, see the [[Web Flow Architecture diagram|Web-Flow-Architecture]].

We will refer to the "authentication and authorization process" as "authentication process" for simplification.

## Web Flow Server

Web Flow Server is the central point which handles the authentication process.

Web Flow consists of following parts:
- **Frontend application** - a web application the user interacts with during the authentication. 
  - This application is written in ReactJS and it communicates with the backend using [[REST API|https://github.com/lime-company/powerauth-webflow/wiki/Web-Flow-REST-API-Reference]] and [[Web Sockets|https://github.com/lime-company/powerauth-webflow/wiki/Web-Socket-Communication-Protocol]].
- **Backend services** - REST services which respond to requests from the frontend application and communicate with other components. 
  - The logic of resolving next step in the operation is handled by the Next Step server, so the Web Flow Backend offloads all such decisions to the Next Step server. Handling of operation updates is done by Next Step, too.
  - Data Adapter is used to retrieve data from backends such as information about the user as well as trigger actions such as sending the authorization SMS with OTP.
  - Mobile Token interacts with Web Flow backend services to obtain information about current operation (retrieved from Next Step Server), signature verification (processed through PowerAuth Server) and push message delivery (requests sent to PowerAuth Push Server).

## Next Step Server

Next Step Server stores information about operations and resolves the next step for each operationy. Various operations with different authentication flows can be configured in Next Step Server.

During the authentication process following communication occurs between Web Flow Server and Next Step Server:
- **Operation is created** - Web Flow Server sends a request to Next Step Server to create an operation and decide its next step. Next Step Server decides the next step of the operation based on its configuration for current operation name.
- **Operation is updated** - user interacts with Web Flow (e.g. submits the login form) and Web Flow Server sends a request to update the existing operation with result of the current step. Next Step server decides the next step based of the operation based on its configuration for current operation name and the result of the authentication step.

Based on Next Step response the following happens in Web Flow:
- a new page is shown to user representing a new authentication step
- same page is shown to the user with an error (the user didn't make any progress in operation)
- the authentication process is completed with a redirect
- an error is shown followed by a redirect with error details

## Data Adapter

Data Adapter connects Web Flow to other backends and serves as an integration component.

Data Adapter handles following use cases:

* User authentication with remote backend based on provided credentials for form based authentication step.
* Retrieve user details for given user ID such as firstname and surname.
* Retrieve bank account information for given user (account names, balances, currencies, etc.).
* Notify backend about form data changes, e.g. when user fills in some data in Web Flow frontend.
* Notify backend about operation status changes: finished operation, failed operation and canceled operation.
* Send authorization SMS messages with OTP code -- message text is prepared and localized, however it needs to be sent by the remote backend.

## Mobile Token

## PowerAuth Server

## PowerAuth Push Server

## PowerAuth Admin

