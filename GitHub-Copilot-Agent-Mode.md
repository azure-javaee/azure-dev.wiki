This doc is to write down the testing result of using GitHub Copilot Agent Mode, to analyze a Java project to generate the `azure.yaml` which describes the metadata of the project.

## Summary

This doc will use the following target scenarios:
   + Single project with Azure dependency
   + Single project with non-Azure dependency (like MySQL or Kafka)
   + Multiple projects with parent pom, with Azure dependency, and a project depends on other projects
   + Multiple projects without parent pom, with Azure dependency, and a project depends on other projects

| Scenario | Testing Result | Used Project | 
| :- |:- |:- |
|[Single project with Azure dependency](#single-project-with-azure-dependency) | ✅ can detect resources, apps ❗️not good at binding envs | [Java App Using Cosmos DB](https://github.com/rujche/samples/tree/azd-enhancement-for-cosmos-db)|
|[Single project with non-Azure dependency (Kafka)](#using-kafka)  | ✅ can detect resources, apps ❗️not good at binding envs| [Java App Using Kafka](https://github.com/haoozhang/Spring-Cloud-Stream-Kafka-Application) |
|[Single project with non-Azure dependency (MySQL)](#using-mysql)  | ✅ can detect resources, apps | [Java App Using Kafka](https://github.com/haoozhang/Spring-Cloud-Stream-Kafka-Application) |
|[Multiple projects with parent pom, with Azure dependency, and a project depends on other projects](#multiple-projects-with-parent-pom) | ❌ can detect resources, apps, and relationships| [PetClinic Microservices](https://github.com/azure-javaee/spring-petclinic-microservices/tree/sjad) | 
|[Multiple projects without parent pom, with Azure dependency, and a project depends on other projects](#multiple-projects-without-parent-pom) | ✅ can detect resources, apps, but not relationships |  [Java backend + Vue Frontend](https://github.com/rujche/todo-java-mongo-aca/tree/azd-enhancement-for-mongo) |

## Set up

 - VS Code Insiders (Version: 1.97.0-insider), and GHCP Edit Agent Mode with Claude 3.5 Sonnet. 

## The prompt

```text
You are an expert on Java and Azure. I am asking you to analyze this project and generate an azure.yaml. This azure.yaml will describe this project. 

The metadata includes: 
- What language is this project written in? 
- What services are used in this project (such as MySQL that can run on Azure, Azure services like Azure Cosmos DB or Azure Service Bus)?
- Which hosting platform to deploy this project (like Azure Container Apps, App Service)?
- Dependency information between the apps and the resources, like which app uses which resource, or which app is going to call other apps. The relationship should be defined under `uses`.
- Whether the application is a web application, if so, which port should be used and if not then it should not have any port specified.
- Which environment variables to set to the application that indicates the binding information between the app and the resource? If a Spring Cloud Azure library has been found, define the environment variables that is used in the Spring Cloud Azure library.
- If database resources are found being used in the application, please figure out the databases/tables/containers should be defined. 
- If messaging resources like Service Bus and Event Hubs are found being used in the application, please figure out the topic/queue/subscription names used.
- There could be several special projects, like Spring Eureka Server, Spring Config Server, Spring Boot Admin, Spring Cloud Gateway, etc. Please figure out the special projects and define the metadata for them.

In this case, I want to deploy this project to Azure Container Apps together with resources that can be provisioned on Azure. Please ignore monitoring services for now.

An example of the azure.yaml would be like:
"""
name: 
  sample-app 
services: 
  web: 
    project: ./web/react-fluent 
    dist: dist 
    language: js 
  api:
    project: ./api
    language: java
resources: 
  cosmos: 
    type: azure.cosmosdb 
  eventhubs:
    type: azure.eventhubs
  servicebus:
    type: azure.servicebus
    topics: 
      - name: topic1
        subscription: 
          - name: sub1
    queues:
      - name: queue1
  mysql: 
    type: azure.mysql 
  redis:
    type: azure.redis
  web: 
    type: azure.containerapps 
    uses: 
    - cosmos-db
    - eventhubs
    - servicebus
    - mysql
    - redis
"""
```

## Output of GHCP 

### Single Project with Azure Dependency
https://github.com/rujche/samples/tree/azd-enhancement-for-cosmos-db

The output `azure.yaml` can detect the app and resource:

```yaml
name: spring-sample-app

services:
  api:
    language: java
    project: .
    host: containerapp
    docker:
      context: .
      dockerfile: Dockerfile
    bindings:
      - port: 8080
    env:
      COSMOS_DATABASE: sample
      # Spring Cloud Azure environment variables
      AZURE_COSMOS_ENDPOINT: ${resources.cosmos.outputs.endpoint}
      AZURE_COSMOS_DATABASE: ${resources.cosmos.outputs.database}
      AZURE_COSMOS_KEY: ${resources.cosmos.outputs.key}
      # Default Azure authentication variables
      AZURE_CLIENT_ID: ${azure.credentials.clientId}
      AZURE_TENANT_ID: ${azure.credentials.tenantId}
      AZURE_CLIENT_SECRET: ${azure.credentials.clientSecret}
    uses:
      - cosmos

resources:
  cosmos:
    type: azure.cosmos
    properties:
      database: sample
      containers:
        - name: users
          partitionKey: /lastName
```


### Single Project with non-Azure Dependency

#### Using Kafka
https://github.com/haoozhang/Spring-Cloud-Stream-Kafka-Application

The output `azure.yaml` can detect the app and resource

```yaml
name: spring-cloud-stream-kafka
services:
  app:
    language: java
    project: .
    docker:
      context: .
      dockerfile: Dockerfile
    host: containerapp
    env:
      SPRING_CLOUD_STREAM_KAFKA_BINDER_BROKERS: ${eventhubs.properties.fqdn}:9093
      SPRING_CLOUD_AZURE_EVENTHUBS_CONNECTION_STRING: ${eventhubs.connectionString}
resources:
  eventhubs:
    type: azure.eventhubs
    properties:
      kafka-enabled: true
      topics:
        - name: sample-topic
          partitionCount: 1
  containerapp:
    type: azure.containerapps
    properties:
      cpu: 1
      memory: 2Gi
      targetPort: 8080
    uses:
      - eventhubs
```

#### Using MySQL

The output `azure.yaml` can detect the resource:

```yaml
name: spring-petclinic
services:
  api:
    project: .
    language: java
    docker:
      context: .
      dockerfile: Dockerfile
    host: containerapp

resources:
  mysql:
    type: azure.mysql.flexibleserver
    properties:
      databases:
        - name: petclinic
  api:
    type: azure.containerapps
    properties:
      ingress:
        external: true
        targetPort: 8080
      env:
        - name: SPRING_PROFILES_ACTIVE
          value: mysql
        - name: SPRING_DATASOURCE_URL
          secretRef: mysql-connection-string
    uses:
      - mysql
```

### Multiple Projects with Parent Pom
https://github.com/azure-javaee/spring-petclinic-microservices/tree/sjad

The output of the `azure.yaml` is not accurate (for example the applicationinsights uses the other projects)

```yaml
name: spring-petclinic-microservices

services:
  discovery-server:
    project: ./spring-petclinic-discovery-server
    language: java
    host: containerapp
    port: 8761

  config-server:
    project: ./spring-petclinic-config-server
    language: java
    host: containerapp
    port: 8888
    uses:
      - discovery-server

  admin-server:
    project: ./spring-petclinic-admin-server
    language: java
    host: containerapp
    port: 9090
    uses:
      - discovery-server

  api-gateway:
    project: ./spring-petclinic-api-gateway
    language: java
    host: containerapp
    port: 8080
    uses:
      - discovery-server
      - config-server
      - customers-service
      - vets-service
      - visits-service

  customers-service:
    project: ./spring-petclinic-customers-service
    language: java
    host: containerapp
    port: 8081
    uses:
      - discovery-server
      - config-server
      - mysql

  vets-service:
    project: ./spring-petclinic-vets-service
    language: java
    host: containerapp
    port: 8082
    uses:
      - discovery-server
      - config-server
      - mysql

  visits-service:
    project: ./spring-petclinic-visits-service
    language: java
    host: containerapp
    port: 8083
    uses:
      - discovery-server
      - config-server
      - mysql

resources:
  mysql:
    type: azure.mysql
    databases:
      - name: petclinic
        tables:
          - owners
          - pets
          - types
          - vets
          - specialties
          - vet_specialties
          - visits
```



### Multiple Projects without Parent Pom

https://github.com/rujche/todo-java-mongo-aca/tree/azd-enhancement-for-mongo

The output of the `azure.yaml` is accurate:

```yaml
name: todo-java-mongo-aca
metadata:
  template: todo-java-mongo-aca@0.0.1-beta
services:
  api:
    project: ./src/api
    language: java
    host: containerapp
    docker:
      context: ./src/api
      dockerfile: Dockerfile
  web:
    project: ./src/web
    language: js
    host: containerapp
    docker:
      context: ./src/web
      dockerfile: Dockerfile

resources:
  database:
    type: azure.cosmos.mongodb
    properties:
      databaseName: todo
  keyvault:
    type: azure.keyvault
  applicationinsights:
    type: azure.monitor.applicationinsights
  api-container-app:
    type: azure.containerapps
    properties:
      project: api
      targetPort: 3100
    uses:
      - database
      - keyvault
      - applicationinsights
  web-container-app:
    type: azure.containerapps
    properties:
      project: web
    uses:
      - api-container-app
      - applicationinsights
```
