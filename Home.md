## Code setup
   1. Clone the code using the command **git clone https://github.com/sathyendran/rest-api.git**
   2. Open the build.gradle using any IDE (Eclipse or IntelliJ IDEA)

## Run using docker
   1. Use the below command to execute it in Docker conatainer

                docker run --rm -p 8080:8080 -d --name rest-api org.sathya/rest-apie
   2. Access the API using Swagger
              
               http://<host IP Adress>:8080/swagger-ui.html#
               Ex : http://localhost:8080/swagger-ui.html#  for Local host1. 1. 
## Exposed API  

       | API        | METHDO           | END POINT |  REQUEST |RESPONSE|
