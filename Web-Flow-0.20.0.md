## Instructions for migration from version 0.19.0 to 0.20.0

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


