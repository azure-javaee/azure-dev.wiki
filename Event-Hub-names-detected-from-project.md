This doc is to collect the mappings between different kinds of Azure Event Hubs dependency and configured property.

| Maven dependency name | Application Property name | Supported |
| -- | -- | -- | 
| com.azure.spring:spring-cloud-azure-stream-binder-eventhubs | spring.cloud.stream.bindings.\<binding name\>.destination | ✅ <br> consume group must be $Default <br> ❌ no support for multi-binder + storage account |
| com.azure.spring:spring-cloud-azure-starter-eventhubs | spring.cloud.azure.eventhubs.event-hub-name <br> spring.cloud.azure.eventhubs.producer.event-hub-name <br> spring.cloud.azure.eventhubs.consumer.event-hub-name <br> spring.cloud.azure.eventhubs.processor.event-hub-name | ✅ |
| com.azure.spring:spring-cloud-azure-starter-integration-eventhubs | hardcode | ✅ |
| com.azure.spring:spring-messaging-azure-eventhubs | hardcode | ✅ |
| org.springframework.cloud:spring-cloud-starter-stream-kafka | spring.cloud.stream.bindings.\<binding name\>.destination | ✅ |
| org.springframework.kafka:spring-kafka | hardcode | ❌ need `spring.kafka.bootstrap-servers` property, it has conflict with stream-binder-kafka when connection string auth |

References:
- [Use Event Hubs in Spring applications](https://learn.microsoft.com/en-us/azure/developer/java/spring-framework/using-event-hubs-in-spring-applications)
- https://github.com/azure-javaee/azure-spring-boot-samples/tree/main/eventhubs