# CST8915 – Lab 2 – Sara Mirzaei

## Demo Video
YouTube Link: https://youtu.be/utbMibCRP4Q


## Reflection Questions

#### 1. What changes did you make to comply with Configurations and Backing Services?
To comply with the Configurations and Backing Services factors of the 12-Factor App methodology, I moved all configuration values such as service URLs,
ports, and RabbitMQ connection details into environment variables stored in .env files. The order-service and product-service now load configuration 
values at runtime instead of relying on hard-coded values. Additionally, RabbitMQ is treated as an external backing service accessed via environment-based
connection strings.

#### 2. Why use environment variables instead of hard-coding?
Using environment variables improves security, flexibility, and portability. Sensitive data such as connection strings and credentials are not exposed in 
source code or version control. Environment variables also make it easier to deploy the same application across multiple environments (development, staging,
production) without modifying the code.

#### 3. Why separate repositories for each microservice?
Having separate repositories allows each microservice to be developed, deployed, and scaled independently. This improves maintainability and supports team
collaboration by reducing coupling between services. It also enables each service to evolve or be replaced without impacting the others, which aligns with
microservices architecture best practices.



## Service Repositories
- Order Service: https://github.com/saraMir26/lab2-order-service
- Product Service: https://github.com/saraMir26/lab2-product-service
- Store Front: https://github.com/saraMir26/lab2-store-front

