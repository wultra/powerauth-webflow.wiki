When creating an operation, you can customize the operation form data. This customization has an effect on how the operation form data is displayed during the operation review step. 

The customization should be done by the client which initiates the operation before the authentication process is initiated.

For more information about operation form data see the [[Next Step REST API|Next-Step-Server-REST-API-Reference#operation-formdata]].

```java

// variable definition
String account = "238400856/0300";
BigDecimal amount = BigDecimal.valueOf(100);
String currency = "CZK";
String note = "Utility Bill Payment - 05/2017";
String dueDate = "2017-06-29";

// operation form data initialization
OperationFormData formData = new OperationFormData();
formData.addTitle("operation.title");
formData.addGreeting("operation.greeting");
formData.addSummary("operation.summary");
formData.addAmount("operation.amount", amount, "operation.currency", currency);
formData.addKeyValue("operation.account", account, OperationFormFieldAttributeFormatted.ValueFormatType.ACCOUNT);
formData.addKeyValue("operation.dueDate", dueDate, OperationFormFieldAttributeFormatted.ValueFormatType.DATE);
formData.addNote("operation.note", note, OperationFormFieldAttributeFormatted.ValueFormatType.TEXT);

// sample operation configuration for bank account choice select
OperationFormFieldConfig bankAccountConfig = new OperationFormFieldConfig();
bankAccountConfig.setId("operation.bankAccountChoice");
bankAccountConfig.setEnabled(false);
bankAccountConfig.setDefaultValue("CZ4043210000000087654321");
formData.getConfig().add(bankAccountConfig);

// operation initialization
final ObjectResponse<CreateOperationResponse> payment = client.createOperation("authorize_payment", data, formData, null);
session.setAttribute("operationId", payment.getResponseObject().getOperationId());
```

Following formats can be specified for operation form data:

- `TEXT` - value is not formatted
- `LOCALIZED_TEXT` - value is localized using localization key from message resources
- `DATE` - value is formatted as date using current locale, expected value format is YYYY-MM-DD
- `NUMBER` - value is formatted as number using current locale
- `AMOUNT` - value is formatted as amount with currency using current locale
- `ACCOUNT` - value is not formatted (reserved for future use)
