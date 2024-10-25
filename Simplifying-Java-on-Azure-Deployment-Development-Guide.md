This documentation is the development guide of the project - **S**implying **J**ava on **A**zure **D**eployment (SJAD).

See also https://aks.ms/sjad.

## Feature branch 

The source code of SJAD is on the `azure-javaee/azure-dev:feature/sjad` branch. This branch will periodically merge the `Azure/azure-dev:main` branch to sync the latest change from upstream.

## Target scenarios

| Scenario| Sample Project | Supported Status |
| :-| :- | :-: |
|Application + MySQL|https://github.com/rujche/spring-petclinic/tree/rujche/use-mysql-support-both-password-and-passwordless|✅|
|Application + PostgreSQL|https://github.com/rujche/spring-petclinic/tree/rujche/use-postgresql-support-both-password-and-passwordless|✅|
|Application + MongoDB|https://github.com/rujche/todo-java-mongo-aca/tree/sample-project-used-todemo-detect-mongodb-in-azd|✅|
|Application + Redis|https://github.com/rujche/samples/tree/azd-enhancemeng-for-redis|✅|
|Application + Service Bus + Spring Cloud Stream | https://github.com/Azure-Samples/ASA-Samples-Event-Driven-Application|✅|
|Application + Event Hubs + Spring Cloud Stream | | ❌|
|Frontend + Backend| | ❌|


## How to deliver the azd command and VSCode plugin

We will use this PR (https://github.com/Azure/azure-dev/pull/4473) as our base, and the pipeline will build the azd command as well as the VS Code extension, like the following:
<img width="1234" alt="image" src="https://github.com/user-attachments/assets/cc2ced69-1220-431c-84fe-f78364d61377">

## How to contribute code

Please create PR targeting the `feature/sjad` branch. And make sure the changes are covered by proper test cases.

## Backlogs

| User story| Milestone | Merged to feature branch | Merged to azd upstream|
| :- | :- | :- | :- |
| Java Analyzer + Maven Project | private preview | ✅ | ✅| 
| Java Analyzer + Spring Project | private preview | ✅ | ❌|
| Project Analyzer + Dockerfile | private preview | ✅ | ✅| 
| AVM Support | private preview | ❌ | ❌| 
| azure.yaml new format output | private preview | ❌ | ❌| 
- [ ] Monolithic web application + PostgreSQL + Password
- [ ] Monolithic web application + PostgreSQL + Passwordless
- [ ] Monolithic web application + MySQL + Password
- [ ] Monolithic web application + MySQL + Passwordless
- [ ] Monolithic web application + MongoDB + Password
- [ ] Monolithic web application + Redis + Password
- [ ] Monolithic web application + Redis + Passwordless
- [ ] Eventdriven application + Service Bus + Spring Cloud Stream + Connection String
- [ ] Eventdriven application + Service Bus + Spring Cloud Stream + AAD
- [ ] Eventdriven application + Service Bus + Spring JMS
- [ ] Eventdriven application + Event Hubs + Spring Cloud Stream + Connection String
- [ ] Eventdriven application + Event Hubs + Spring Cloud Stream + AAD
- [ ] Eventdriven application + Kafka + Spring Cloud Stream
- [ ] Microservice application + Service Discovery
- [ ] Blogpost for installation, instructions, and guide

***

 

