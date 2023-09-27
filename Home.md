## Project Overview
"We Do List" is a collaborative task management platform designed to help groups of people coordinate and manage tasks efficiently. Whether it's a project team, a household, a club, or any group with shared responsibilities, this platform will provide a centralized hub for task organization, delegation, tracking, and communication. Users can create and manage tasks, assign them to friends, set deadlines, and monitor progress, all while fostering effective collaboration.

## Roles

- Project Lead: Richard
- Project Manager: Ashay
- Development Lead: Divyamshu
- Architect: Prateek
- Frontend Developers: Ashay, Akash
- Backend Developers: Ashay, Divyamshu
- DevOps lead: Prateek
- Test Lead: Pranay
- UX Designer: Akash
- Risk Management: Akash
- Requirements Engineer: Prateek

## Communications Plan


### Working team meetings
Every Wednesday 6:30pm to 7:30pm

### Issues meetings

Issue meetings will be called Triage calls, and will be at fixed schedules since the team does not have availability apart from this time. This meeting will only happen if there's any blocker. Apart from these issue meetings, any internal code issues that can be resolved one on one will take place during these below-mentioned times.
<br/><b>Triage meeting </b>
<br/>Every Monday, Thursday, and Saturday 10am to 11am 
<br/>Every Wednesday 8pm to 9pm


### Status meetings
Monday, Thursday, Saturday 9am to 9:30am

## Timeline and Milestones
Milestones will be bi-weekly which will mark the end of Sprints. This are estimated timelines and will change based of Team velocity
<br/><b>Sprint 1:</b> Service Architecture, UI WireFrames, API Openspec Documentation, DB schema
<br/><b>Sprint 2:</b> CI/CD Configuration, Login, Task management Page and Apis, Dashboard APIs, Search APIs
<br/><b>Sprint 3:</b> Dashboard UI, Search UI, Notification APIs, Collaboration APIS
<br/><b>Sprint 4:</b> Collaboration UI, Unit test cases for Login, Task management Page and Apis, Dashboard APIs, Search APIs
<br/><b>Sprint 5:</b> Bug Fixes Unit test cases for Collaboration APIS, Smoke Testing, End to End Testing
<br/><b>Sprint 6:</b> Bug Fixes and Testing

## Requirements
1. **User Registration and Authentication:**
   - Users must be able to create accounts.
   - Users should be able to log in securely.
   - Password reset functionality should be provided.

2. **Dashboard:**
   - A user-friendly dashboard should be available upon login.
   - The dashboard should display a summary of tasks and notifications.
   
3. **Task Management:**
   - Users must be able to create tasks with titles, descriptions, and deadlines.
   - Tasks should support categorization or tagging for better organization.
   - Task priority levels (e.g., high, medium, low) should be available.
   - Users should be able to assign tasks to other team members.
   - Tasks should have status (e.g., to-do, in-progress, completed).
   
4. **Collaboration and Communication:**
   - Users should be able to comment on tasks for collaboration.
   - Notifications should be sent to users when they are assigned a task or when a task is updated.
   
5. **User Roles and Permissions:**
   - Different user roles (e.g., project lead, developer, tester) should have different access levels and permissions.
   - Access control should be implemented to restrict unauthorized access to certain features.

6. **Scheduling and Meetings:**
   - The platform should support scheduling team meetings and issue triage meetings.
   - Users should be able to view and edit meeting schedules.

7. **Version Control and Code Review:**
   - The system should enforce version control for code development.
   - Code review should be integrated into the platform.
   
8. **Testing and Quality Assurance:**
   - The platform should support unit testing, integration testing, and end-to-end testing.
   - Test results and coverage should be tracked and reported.
   
9. **Documentation:**
   - API documentation should be available.
   - Code documentation and comments should be encouraged for maintainability.

10. **Continuous Integration and Continuous Deployment (CI/CD):**
    - CI/CD pipelines should be configured for automated testing and deployment.
    
11. **User Experience (UX):**
    - The platform should have an intuitive and user-friendly interface.
    - UX design should be based on wireframes.

12. **Project Timeline and Milestones:**
    - The platform should provide a timeline view of project milestones.
    

These requirements should serve as a foundation for the development and implementation of the "We Do List" platform, ensuring that it meets the needs of the project team and its intended users while addressing potential risks and challenges.


## Risks
<b>Integration failure</b><br/>
Code Review: No merge direct merge to main branch. Feature branch will be used to develop certain features and then merged into the main branch after a successful PR Review.
<br/>
<b>Scope Creep:</b><br/>
Expanding project scope beyond initial requirements. Strict adherence to the project scope document and change control procedures should be done.
<br/>
<b>Inadequate Testing:</b><br/>
If testing is not thorough, critical issues may go unnoticed, leading to poor platform quality. We need to establish a comprehensive testing plan, including unit, integration, and user acceptance testing, and continuously monitor and track test coverage and results. Conduct test reviews to identify and address gaps.
<br/>

## Assumptions 
<b>User Adoption and Engagement:</b> Assumption that users will adopt the platform and actively engage with it for task management. This assumes that there is a genuine need for such a platform within your target user groups.