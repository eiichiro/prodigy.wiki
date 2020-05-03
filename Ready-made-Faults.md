Prodigy provides some ready-made fault classes available by default.

dummy
---
### Description
Prints trace logging on the activation and deactivation as a controller. Prints trace logging on all method invocations to intercept and proceeds the original invocation as an interceptor. No side effect.

### Class
`io.eiichiro.prodigy.faults.DummyFault`

### Type
Controller and Interceptor

### Parameters
N/A

dynamodb-error
---
### Description
Intercepts all method invocations on `com.amazonaws.services.dynamodbv2.AmazonDynamoDB` and throws an exception with the specified HTTP status code and error code.

### Class
`io.eiichiro.prodigy.faults.AmazonDynamoDBErrorFault`

### Type
Interceptor

### Parameters
* `statusCode`
  - Required
  - Type: `Integer`
* `errorCode`
  - Optional
  - Type: `String`

The following pairs of `statusCode` and `errorCode` are valid for identifying exception to be thrown. Any other cases cause violations at the validation.
