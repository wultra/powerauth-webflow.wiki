---
layout: page
title: Migration from 0.19.0 to 0.20.0
---

### Generalized method for decorating form data in Data Adapter

In previous releases, Data Adater interface contained method:

```java
BankAccountListResponse fetchBankAccounts(String userId, String operationName, String operationId, OperationFormData formData)
```

This method has been replaced by:
```java
DecorateOperationFormDataResponse decorateFormData(String userId, OperationContext operationContext)
```

Additionally almost all methods in Data Adapter interface contain the `OperationContext` object which provides access to:
* Operation ID
* Operation name
* Operation data
* Operation form data

### DB Migration to BCrypt

With the new version of PowerAuth Web Flow, plain-text credentials are no longer allowed. As a result, OAuth 2.0 client credentials need to be migrated to use `bcrypt` algorithm.

To migrate existing database, first generate `bcrypt` values of existing passwords, for example like so:

```sh
$ htpasswd -bnBC 12 "" changeme | tr -d ':\n' | sed 's/$2y/$2a/'
$2a$12$XNPTj1HKxC4ORnKYo1gUkOybWYydJkCh9jbjQ1lBKgXIH0U6mTZe2
```

Of course, you can use any means for generating `bcrypt` values (maybe except for untrusted online generators, for obvious reasons) and any sufficient value of `bcrypt` cost (we use `12` in the example above).

After that, you need to update database record for given OAuth 2.0 client instance, in our case identified by `client_id` value:

```sql
UPDATE oauth_client_details SET client_secret='$2a$12$kJQvZfvet52pFIwyxUjbOev4kok7P07nc..cs2FzYBEgcIi.w2mjC' WHERE client_id='democlient'
```

### Separation of Data Adapter model

Data Adapter now uses it's own model class for FormData and related model classes to avoid dependency on Next Step model.

See: https://github.com/lime-company/powerauth-webflow/blob/develop/powerauth-data-adapter-model/src/main/java/io/getlime/security/powerauth/lib/dataadapter/model/entity/FormData.java

### Migration of Data Adapter project

Sample Data Adapter implementation has been moved to: https://github.com/lime-company/powerauth-webflow-customization

The Data Adapter source code is no longer part of the powerauth-webflow repository except for Data Adapter model and Data Adapter client projects.

### Logging of Web Flow

Web Flow now contains not only SEVERE level log messages, however it contains many new WARNING, INFO and FINE log messages. You can change the default log level using application.properties, for instance:

```properties
logging.level.io.getlime.security=FINE
```

The default log level is INFO.

### Support for banners

When creating a new operation you can specify banners which are displayed as messages with an icon above the operation.

Examples:
```
formData.addBanner(BannerType.BANNER_ERROR, "banner.error");
formData.addBanner(BannerType.BANNER_WARNING, "banner.warning");
formData.addBanner(BannerType.BANNER_INFO, "banner.info");
```

The messages are localized using message resources based on provided localization keys.

Banners can be also inserted above any form data fields:

```java
Attribute attr = formData.addBankAccountChoice(BANK_ACCOUNT_CHOICE_ID, bankAccounts, choiceEnabled, defaultValue);
formData.addBannerBeforeField(BannerType.BANNER_WARNING, "banner.invalidAccount", attr);
```

### Simplified interface for form data field value formatting

The `ValueFormatType` enumeration was moved to a standalone enum file to simplify the API:

Example:
```java
formData.addKeyValue("operation.dueDate", paymentForm.getDueDate(), ValueFormatType.DATE);
```

### Added "heading" form data type

The new "heading" data type can be added to an operation

Example:
```java
formData.addHeading("operation.heading", "Something important", ValueFormatType.TEXT);
```
