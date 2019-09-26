# Spring cloud microservices architecture 

   This project gathers a set of repositories, in which an example of architecture oriented to microservices based on Spring Cloud uses is defined. Characteristics that are contemplated

* Self-reliant
* Specialized
* Registration and self-discovery 
* Failure tolerance
* Load balancing
* Centralized configuration


## Defined microservices

### Eureka Server. Discovery Server

   This registration and discovery service is essential and critical in a microservice-oriented application as without it customers cannot find the services they need. Since it is an essential service, it must always be available, and for this purpose it is advisable to create a cluster of registry and discovery services so that in the event that an instance of this service fails, other instances are available to customers. To do this we define the following configuration in the Eureka service.

[Eureka Server Repository](https://github.com/ajyanreyu/eureka-server)



Eureka imagen here!!


