# We Do List
To-Do List App - With Friends

## Description: 
"We Do List" is a collaborative task management platform designed to help groups of people coordinate and manage tasks efficiently. Whether it's a project team, a household, a club, or any group with shared responsibilities, this platform will provide a centralized hub for task organization, delegation, tracking, and communication. Users can create and manage tasks, assign them to friends, set deadlines, and monitor progress, all while fostering effective collaboration.

## Mission Statement:
> "Our mission is to simplify task management and enhance collaboration within groups by providing a user-friendly and feature-rich platform. We aim to help friends and communities organize their work, improve productivity, and achieve their goals together."

## Tech Stack:
To build "We Do List," we'll utilize the following technology stack:
-	MERN Stack:
	- MongoDB: For storing task data and user information.
	- Express.js: To create the backend API and handle routing.
	- React.js: To develop the frontend user interface.
	- Node.js: For server-side scripting and application logic.
-	Project Management:
	- JIRA: To track User Stories and project velocity through out 4 sprints.
-	Azure Cloud Services:
	- Azure App Service: To host the web application and backend server.
	- Azure Active Directory: For user authentication and authorization.
	- Azure Functions: For serverless functionality, such as email notifications or background tasks.
	- Azure DevOps: For CI/CD pipelines and project management.
 - 	Codacy: Code Coverage and Quality

## Key features:

<b>User Authentication:</b> Users can create accounts or sign in using email, social media accounts, or single sign-on (SSO) options.
<b>Dashboard:</b> A personalized dashboard where users can create, manage, and view their task lists. Users can also join or create groups for collaborative task management.
<b>Task Management:</b>
-          Create Tasks: Users can add tasks to their personal lists or group lists.
-          Prioritization: Tasks can be assigned priorities and due dates.
-          Task Categories: Organize tasks into categories or projects.
-          Status Updates: Users can mark tasks as completed or in progress.
<b>Collaboration:</b>
-          Group Lists: Create lists that are accessible to specific groups of users.
-          Task Assignment: Assign tasks to specific individuals within the group.
-          Comments: Users can leave comments on tasks to discuss details or updates.
<b>Notifications:</b> Receive notifications for task assignments and updates using push notification and emails.
<b>Search and Filters:</b> Enable users to search for tasks and apply filters based on various criteria.
<b>Analytics and Reporting:</b> Provide insights into task completion rates, group productivity, and individual contributions.
<b>Notifications:</b> Implement email and push notifications for task updates, reminders, and important announcements.

## Technology Feature:
<b>Code Management and Versioning:</b> Github
https://github.com/sabudanakichdi/to-do-list-with-friends
<b>Authentication and Security:</b>
-          Implement JWT (JSON Web Tokens) for secure authentication.
-          Ensure data encryption in transit and at rest.
-          Implement role-based access control (RBAC) using Azure AD for user permissions.
<b>Testing and Quality Assurance:</b>
-          Implement rigorous testing practices to ensure reliability and security.
-          Unit Testing: using Jasmine Unit Test Framework
-          Integration Testing: Using CI/CD in Azure Pipeline
-          Smoke Testing: Testing based on Smoke Scenario
-          End to End testing: Manual test of all features
-          Codacy: Code Coverage and Quality
<b>Continuous Integration/Continuous Deployment (CI/CD):</b>
-           Set up Azure DevOps pipelines for automated testing, deployment, and monitoring.
![Azure CI/CD Flow](https://github.com/sabudanakichdi/to-do-list-with-friends/blob/main/images/WeDoApp_CICD.jpg)