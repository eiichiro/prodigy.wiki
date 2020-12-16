If you want to understand how Prodigy works, walk through the following description. The diagram here represents overall architecture of Prodigy.

![](https://github.com/eiichiro/prodigy/wiki/images/arch.jpg)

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
`inject` command in CLI sends a request to the API endpoint for scheduling a new fault entry with the specified name and parameters. API Handler finds the fault class in Fault Repository who has the specified name and constructs a new instance with the specified parameters. If the instance is a Validator, API Handler validates the parameters. If there is no violations, then API Handler creates a new fault entry in Fault Scheduler with 'ACTIVE' state.

A new fault entry creation is tracked by Scheduler Queue and it triggers Scheduler Handler asynchronously. Scheduler Handler finds the fault class in Fault Repository who has the name in the entry and constructs a new instance with the parameters again. If the instance is a Controller, Scheduler Handler activates it to control Resource to start simulating failure.

Fault classes in Fault Repository and fault entries in Fault Scheduler are periodically synchronized with the local cache in API Handler and Scheduler Handler in order to find classes and construct instances faster.

### Ejecting fault
`eject` command in CLI sends a request to the API endpoint for unscheduling existing fault entry of the specified id. API Handler finds the fault entry in Fault Scheduler and updates it with 'INACTIVE' state.

A fault entry update is tracked by Scheduler Queue and it triggers Scheduler Handler asynchronously. Scheduler Handler finds the fault class in Fault Repository who has the name in the entry and constructs a new instance with the parameters. If the instance is a Controller, Scheduler Handler deactivates it to control Resource again to stop simulating failure.

### Listing fault entries
`status` command in CLI sends a request to the API endpoint for listing existing fault entries in Fault Scheduler. API Handler scans fault entries in Fault Scheduler without local cache access and returns them.

### Pushing fault JAR
`push` command in CLI sends a request to the API endpoint for saving the specified JAR file in Fault Repository. API Handler forwards the request to Fault Repository.

### Listing fault classes
`faults` command in CLI sends a request to the API endpoint for listing existing fault classes in Fault Repository. API Handler scans fault classes in Fault Repository without local cache access and returns them.

### Accessing to resource from application
When Prodigy runtime starts in Application, it finds the fault classes in Fault Repository of all active entries in Fault Scheduler and constructs them with the parameters stored. If a method is invoked on Prodigy-adapted clients to access to Resource, Prodigy runtime applies all of the Interceptor instances to the invocation to manipulate it for simulating failure.

Fault classes in Fault Repository and fault entries in Fault Scheduler are periodically synchronized with the local cache in Application too in order to find classes and construct instances faster there.
