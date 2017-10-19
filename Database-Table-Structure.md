## Introduction

Web Flow requires a database to store data. It is tested with MySQL and Oracle, but should be easily adapted to any other SQL database which supports JDBC.

Web Flow can coexist with PowerAuth in the same database or it can use a different database.

## Database Scripts

### MySQL
* [create_schema.sql](https://github.com/lime-company/powerauth-webflow/blob/master/powerauth-webflow-docs/sql/mysql/create_schema.sql) - DDL script for creating the database schema
* [initial_data.sql](https://github.com/lime-company/powerauth-webflow/blob/master/powerauth-webflow-docs/sql/mysql/initial_data.sql) - script with initial data
* [drop_schema.sql](https://github.com/lime-company/powerauth-webflow/blob/master/powerauth-webflow-docs/sql/mysql/drop_schema.sql) - drop schema script

### Oracle

* [create_schema.sql](https://github.com/lime-company/powerauth-webflow/blob/master/powerauth-webflow-docs/sql/oracle/create_schema.sql) - DDL script for creating the database schema
* [initial_data.sql](https://github.com/lime-company/powerauth-webflow/blob/master/powerauth-webflow-docs/sql/oracle/initial_data.sql) - script with initial data
* [drop_schema.sql](https://github.com/lime-company/powerauth-webflow/blob/master/powerauth-webflow-docs/sql/oracle/drop_schema.sql) - drop schema script

## Database Tables

### Database Tables Related to OAuth 2.0

* **oauth_client_details** - the table stores details about OAuth2 client applications. Every Web Flow client application should have a record in this table. See [JdbcClientDetailsService.java](https://github.com/spring-projects/spring-security-oauth/blob/master/spring-security-oauth2/src/main/java/org/springframework/security/oauth2/provider/client/JdbcClientDetailsService.java).

* **oauth_client_token** - the table stores OAuth2 tokens for retrieval by client applications. See [JdbcClientTokenServices.java](https://docs.spring.io/spring-security/oauth/apidocs/org/springframework/security/oauth2/client/token/JdbcClientTokenServices.html).

* **oauth_access_token** - the table stores OAuth2 access tokens. See [JdbcTokenStore.java]( https://github.com/spring-projects/spring-security-oauth/blob/master/spring-security-oauth2/src/main/java/org/springframework/security/oauth2/provider/token/store/JdbcTokenStore.java).

* **oauth_refresh_token** - the table stores OAuth2 refresh tokens. See [JdbcTokenStore.java]( https://github.com/spring-projects/spring-security-oauth/blob/master/spring-security-oauth2/src/main/java/org/springframework/security/oauth2/provider/token/store/JdbcTokenStore.java).

* **oauth_code** - the table oauth_code stores data for the OAuth2 authorization code grant. See [JdbcAuthorizationCodeServices.java](https://github.com/spring-projects/spring-security-oauth/blob/master/spring-security-oauth2/src/main/java/org/springframework/security/oauth2/provider/code/JdbcAuthorizationCodeServices.java)





