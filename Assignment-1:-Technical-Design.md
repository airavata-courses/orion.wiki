# Assignment 1: Technical Design


## Architecture

![Architecture Diagram](https://github.com/airavata-courses/orion/blob/a1-documents/architecure_diagram.png?raw=true)

## User Interface:
-The front end was developed using React  
-Google Auth  has been implemented for easy Sign on.
-The front end sends an API request to the API Gateway which routes the request to the intended microservice 

##API Gateway : 
-The API Gateway has been built using Express js(javascript)
- 


## Registry Microservice : 
- The registry has been built using the Spring Boot Framework (java)
- The registry takes care of the database update of the audit trails 


## Data Ingester Microservice :
-The Data Ingestor has been built using Node.js


## Storm Detection Micro Service : 
- The micro service has been built using Django Framework 
 



