# Build and run the Petclinic standalone

### first build the Dockerfile:

```
    Docker build -t spring-petclinic:v01
```


### you can run the Dockerfile using command:
```
    docker container run -it --name spring-petclinic -p 8080:8080 spring-petclinic:v01
```



----------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------

# Run the spring-petclinic App and connect it with mysql DB manually

## Manual Docker Commands 

### This method involves running each container manually and linking them. 

### Create a Docker Network:

```
docker network create petclinic-net
```

### Run the MySQL Container:

```
docker run -d --name mysql \
  --network petclinic-net \
  -e MYSQL_ROOT_PASSWORD=root \
  -e MYSQL_DATABASE=petclinic \
  -e MYSQL_USER=petclinic \
  -e MYSQL_PASSWORD=petclinic \
  -v mysql_data:/var/lib/mysql \
  mysql:8.0
  ```

### Build the Petclinic Docker Image using a Dockerfile:

```
docker build -t petclinic-app .
```

### Run the Petclinic Container:

```
# docker run -d --name petclinic-app-mysql \
  --network petclinic-net \
  -p 8080:8080 \
  spring-petclinic:v03

# docker run -e MYSQL_URL=jdbc:mysql://mysql:3306/petclinic -e SPRING_PROFILES_ACTIVE=mysql --network petclinic-net --name petclinic-app -p 8080:8080 petclinic-app
  ```


### you can use the below command to list the image, containers and  network.
```
docker image ls
docker container ls
docker network ls
```
### The app will now be available at http://localhost:8080.