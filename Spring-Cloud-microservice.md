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

`<dependency>
     <groupId>org.springframework.cloud</groupId>
      <artifactId>spring-cloud-starter-eureka-server</artifactId>
</dependency>`

`@SpringBootApplication
@EnableEurekaServer
public class EurekaServerApplication {

    public static void main(String[] args) {
        SpringApplication.run(EurekaServerApplication.class, args);
    }

}`


      The main configuration property to form the cluster is eureka.client.serviceURL.defaultZone where a hostname list is specified where the registry and discovery servers are. 

`spring:
  application:
    name: eureka-server-service


server:
  port: 8761

# Eureka is registered as both server and client, since the client is not going to be used we define
# the configuration to false
eureka:
  client:
    register-with-eureka: false
    fetch-registry: false`

Eureka imagen here!!


