## Introduction

Web Flow requires a database to store data. It is tested with MySQL and Oracle, but should be easily adapted to any other SQL database which supports JDBC.

Web Flow can coexist with PowerAuth in the same database or it can use a different database.

## Database scripts

### MySQL
* [create_schema.sql](https://github.com/lime-company/powerauth-webflow/blob/master/powerauth-webflow-docs/sql/mysql/create_schema.sql) - DDL script for creating the database schema
* [initial_data.sql](https://github.com/lime-company/powerauth-webflow/blob/master/powerauth-webflow-docs/sql/mysql/initial_data.sql) - script with initial data
* [drop_schema.sql](https://github.com/lime-company/powerauth-webflow/blob/master/powerauth-webflow-docs/sql/mysql/drop_schema.sql) - drop schema script

### Oracle

* [create_schema.sql](https://github.com/lime-company/powerauth-webflow/blob/master/powerauth-webflow-docs/sql/oracle/create_schema.sql) - DDL script for creating the database schema
* [initial_data.sql](https://github.com/lime-company/powerauth-webflow/blob/master/powerauth-webflow-docs/sql/oracle/initial_data.sql) - script with initial data
* [drop_schema.sql](https://github.com/lime-company/powerauth-webflow/blob/master/powerauth-webflow-docs/sql/oracle/drop_schema.sql) - drop schema script
