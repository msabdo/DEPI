first build the Dockerfile:

Docker build -t spring-petclinic:v01

you can run the Dockerfile using command:

docker container run -it --name spring-petclinic -p 8080:8080 spring-petclinic:v01

