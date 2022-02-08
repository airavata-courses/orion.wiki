# Assignment 1: Technical Design


## Architecture

![Architecture Diagram](https://github.com/airavata-courses/orion/blob/a1-documents/architecure_diagram.png?raw=true)

## Front-End : User Interface:
- The front end was developed using React  
- Google Auth  has been implemented for easy Sign on.
- The front end sends an API request to the API Gateway which routes the request to the intended microservice 
- Once the requested data is generated at the backend  the gateway routes the response back to the UI and the user is able to see the requested reflectivity graph

## API Gateway : 
 - The API Gateway has been built using Express js(java script)
 - Every interaction to the UI  and between the backend services happens only through the UI . 



## Registry Microservice : 
- The registry has been built using the Spring Boot Framework (java)
- The registry takes care of the database update of the audit trails 


## Data Ingester Microservice :
-The Data Ingestor has been built using Node.js


## Storm Detection Micro Service : 
- The micro service has been built using Django Framework 
 


## End to End Flow : 
- A post request is sent to the Gateway
- The ga




