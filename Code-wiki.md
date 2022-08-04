## RabbitMQ:
https://www.rabbitmq.com/documentation.html

### Pulling image from DockerHub:
docker run -d --hostname rabbit-host --name rabbit-storeenterprise -p 15672:15672 - p 5672:5672 rabbitmq:management