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

### CICD Flow Diagram
![CICD Flow Diagram](https://github.com/sabudanakichdi/to-do-list-with-friends/blob/main/images/WeDoApp_CICD.jpg)

## Non-Functional requirements

Non-functional requirements (NFRs) for the "To Do List" collaborative task management platform with friends can help ensure that the application not only meets its functional requirements but also delivers a high-quality, secure, and performant user experience. Here are some non-functional requirements for this project:

### Performance:

* Response Time: The application should respond to user interactions (e.g., task creation, updates) within 1-2 seconds to provide a snappy user experience.
* Scalability: The platform should handle an increasing number of users and tasks while maintaining performance. It should scale horizontally to accommodate growth.
### Security:
* Data Encryption: All data should be encrypted at rest and in transit to protect user information and task data.
* Authentication and Authorization: Implement secure user authentication using JWT, and ensure that role-based access control (RBAC) is enforced to restrict access to specific features and data.
### Availability and Reliability:
* Uptime: Aim for at least 99.9% uptime, ensuring that the platform is available and reliable for users.
* Disaster Recovery: Implement a disaster recovery plan to minimize downtime in the event of server or infrastructure failures.
### Data Backup and Recovery:
* Regular Backups: Schedule automated backups of user data to prevent data loss.
* Data Recovery: Develop a data recovery process to restore user data in case of accidental deletion or corruption.
### Scalability:
* Horizontal Scaling: Ensure that the application can scale horizontally by adding more server instances to handle increased user loads.
* Vertical Scaling: Implement vertical scaling mechanisms to accommodate increased data storage and processing requirements.
### Usability:
* Accessibility: Ensure that the platform complies with accessibility standards (e.g., WCAG) to make it accessible to users with disabilities.
* Cross-Platform Compatibility: The application should function smoothly on various platforms, including web browsers and desktops.
* Performance Optimization: Continuously optimize the user interface to improve load times and responsiveness.
### Compliance:
* GDPR Compliance: Ensure compliance with data protection regulations such as GDPR, including providing mechanisms for user data access and deletion.
* Legal Compliance: Comply with other relevant legal and regulatory requirements based on the regions where the platform is available.
### Documentation:
* User Documentation: Provide comprehensive user documentation to help users navigate and utilize the platform effectively.
* Developer Documentation: Create detailed developer documentation, including API documentation and guidelines for contributing to the project.
### Monitoring and Analytics:
* Monitoring: Implement monitoring and alerting tools to proactively detect and address issues related to performance, security, and availability.
* Analytics: Collect and analyze user behavior and platform usage data to improve the user experience and identify areas for enhancement.
### Code Quality and Testing:
* Code Quality: Enforce code quality standards and continuous code reviews using tools like Codacy.
* Testing: Perform comprehensive testing, including unit testing, integration testing, smoke testing, and end-to-end testing, to ensure the platform's reliability and correctness.
### Continuous Integration/Continuous Deployment (CI/CD):
* CI/CD Pipeline: Maintain a robust CI/CD pipeline using Azure DevOps to automate testing, deployment, and monitoring processes.
### External Integrations:
* Third-Party Integrations: Ensure that any third-party services or integrations used in the platform are well-documented and tested for reliability.
These non-functional requirements are crucial for ensuring the "To Do List" platform delivers a secure, reliable, and high-performance experience to users and complies with relevant regulations and quality standards.


## Assumptions
- We assume that the user using the system will be computer literate, and have access to the internet at all times.<br/>
- The systems and services will be available and properly configured.<br/>
- The software will adhere to regulatory compliances.<br/>
- The software will be used in a secure network environment.
- The User devices are compatible.
- The Users are able to provide correct credentials during authentication.
- Users will provide genuine feedback and report issues with regards to feasibility.
- The platform will not be under attack from unexpected sources.



