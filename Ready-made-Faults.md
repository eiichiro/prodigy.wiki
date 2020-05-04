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

| statusCode | errorCode |
| --- | --- |
| `400` | `"AccessDeniedException"` |
| `400` | `"IncompleteSignature"` |
| `400` | `"InvalidAction"` |
| `400` | `"InvalidParameterCombination"` |
| `400` | `"InvalidParameterValue"` |
| `400` | `"InvalidQueryParameter"` |
| `400` | `"MissingAction"` |
| `400` | `"MissingParameter"` |
| `400` | `"RequestExpired"` |
| `400` | `"ThrottlingException"` |
| `400` | `"ProvisionedThroughputExceededException"` |
| `400` | `"RequestLimitExceeded"` |
| `400` | `"ResourceNotFoundException"` |
| `400` | `"ItemCollectionSizeLimitExceededException"` |
| `400` | `"ConditionalCheckFailedException"` |
| `400` | `"TransactionConflictException"` |
| `403` | `"InvalidClientTokenId"` |
| `403` | `"MissingAuthenticationToken"` |
| `403` | `"OptInRequired"` |
| `404` | None |
| `404` | `"MalformedQueryString"` |
| `500` | `"InternalFailure"` |
| `500` | `"InternalServerError"` |
| `503` | None |
| `503` | `"ServiceUnavailable"` |
