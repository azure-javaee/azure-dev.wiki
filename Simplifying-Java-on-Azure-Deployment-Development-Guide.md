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



