## Overview
In the architecture, the blocks are representative and each block may contain a Load balancer and an Autoscaling group for the specific type of the server. The user create a user login and corresponding data is fetched from the database by the api server, packaged into an api and consumed by the frontend. When a user updates a task, the server sends the request to the notification service that directly send the notification to the frontend bypassing the api server. The log server keeps log of the activities performed by the system. The database backs itself periodically to prevent data loss in case of a database failure.

## Technology Stack

MERN Stack:
* MongoDB: For storing task data and user information.
* Express.js: To create the backend API and handle routing.
* React.js: To develop the frontend user interface.
* Node.js: For server-side scripting and application logic.

### Languages
JavaScript

### Tools

Project Management:
 * JIRA: To track User Stories and project velocity throughout 4 sprints.

Azure Cloud Services:
*  Azure App Service: To host the web application and backend server.
*  Azure Active Directory: For user authentication and authorization.
*  Azure Functions: For serverless functionality, such as email notifications or background tasks.
*  Azure DevOps: For CI/CD pipelines and project management.

### Infrastructure
 EC2, DynamoDB, SNS

## Solution Design

### High-level Context view
![Architectural diagram](https://github.com/sabudanakichdi/to-do-list-with-friends/blob/main/images/Highleveldiagram.png)

### Container view
![Container View](https://github.com/sabudanakichdi/to-do-list-with-friends/blob/main/images/Contextdiag.jpeg)

### Architectural Block Diagram
![Architectural View](https://github.com/sabudanakichdi/to-do-list-with-friends/blob/main/images/archdiag.jpg)

### Service Architecture
![Service Architecture](https://github.com/sabudanakichdi/to-do-list-with-friends/blob/main/images/Service%20Architecture.drawio.svg)

### CICD Flow Diagram
![CICD Flow Diagram](https://github.com/sabudanakichdi/to-do-list-with-friends/blob/main/images/WeDoApp_CICD.jpg)


## Assumptions
- We assume that the user using the system will be computer literate, and have access to the internet at all times.<br/>
- The systems and services will be available and properly configured.<br/>
- The software will adhere to regulatory compliances.<br/>
- The software will be used in a secure network environment.
- The User devices are compatible.
- The Users are able to provide correct credentials during authentication.
- Users will provide genuine feedback and report issues with regards to feasibility.
- The platform will not be under attack from unexpected sources.
