Microservices Architecture:

Microservices architecture allows to avoid monolith application for large system. It provides loose coupling between collaborating processes which running independently in different environments with tight cohesion.

discovery-microservice-server (Eureka Discovery Service):

http://localhost:1112/:

Spring Cloud support several ways to implement service discovery but for this we are going to use Eureka created by Netflix. Spring Cloud provide several annotation to make it use easy and hiding lots of complexity. Each service typically deployed as multiple instances for fault tolerance and load sharing. We will use Netflix Ribbon, it provides several algorithms for Client-Side Load Balancing. Spring provide smart RestTemplate for service discovery and load balancing by using @LoadBalanced annotation with RestTemplate instance.
Sample Architecture
 



All the below services are registered and running.

 
 

HyponatemiaService:

This service is developed as the per the ppt shared.

http://localhost:3333/ 





webclient-microservice-server:

It is the front end to test the services. As of now the testing is completed for the Hyponatemia service.

http://localhost:8080/

 


Value 35 is given as input and output is Hyponatemia as highlighted.

 


Value 139 is given as input and output is NonHyponatemia as highlighted.





 










