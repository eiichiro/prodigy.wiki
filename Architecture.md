If you want to understand how Prodigy works, walk through the following explanation. The diagram here describes overall architecture of Prodigy.

Component
---
### CLI
CLI takes commands to operate Prodigy.

### Control Plane Stack
Control plane deployed in your AWS account for simulating failures. There are several components inside it.

#### API and API Handler
API exposes HTTP endpoints to receive requests from CLI. It is built on top of Amazon API Gateway. API Handler is a processor for requests from CLI located behind API. API Handler is implemented as an AWS Lambda function.

#### Fault Repository
Fault Repository stores JAR files in which fault classes to be deployed are packaged. It is built on top of Amazon S3.

#### Fault Scheduler, Scheduler Queue and Scheduler Handler
Fault Scheduler manages fault entries with the name, id, status of 'ACTIVE' or 'INACTIVE' and parameters specified. It is built on top of Amazon DynamoDB. Scheduler Queue tracks status change events for fault entries in Fault Scheduler. Scheduler Queue is built on top of Amazon DynamoDB Streams. Scheduler Handler is a processor for status change events from Scheduler Queue. Scheduler Handler is implemented as an AWS Lambda function.

### Application
Your application written in Java to access to Resource.

### Resource
General resources failures simulated or controlled to simulate failures.

Interaction
---
### Deploying Prodigy
`deploy` command in CLI creates AWS resources for Control Plane Stack and related IAM policies with the specified profile name with AWS CloudFormation. After the CloudFormation stack creation completes, the command updates the configuration file in local with the profile name and the base URL of HTTP endpoints to send requests.

### Injecting fault
`inject` command in CLI

### Ejecting fault
### Listing fault entries
### Pushing fault JAR
### Listing fault classes
### Accessing to resource from application
