# TYME

## Navigation
[1. Introduction](https://github.com/Team8-Tyme/tyme/wiki#1-introduction)

[2. Description](https://github.com/Team8-Tyme/tyme/wiki#2-description)

[3. Requirements](https://github.com/Team8-Tyme/tyme/wiki#3-requirements)

[4. Overview](https://github.com/Team8-Tyme/tyme/wiki#4-overview)

[5. Technologies](https://github.com/Team8-Tyme/tyme/wiki#5-technologies)

[6. Diagrams](https://github.com/Team8-Tyme/tyme/wiki#6-diagrams)

[7. Prioritization](https://github.com/Team8-Tyme/tyme/wiki#7-prioritization)

***

## 1. Introduction
### Purpose
The purpose of this document is to provide a detailed description of the web-based app tyme. Tyme is a productivity app designed to track the habits of users through task management and prioritization. Users will have the ability to add tasks and organize them based on a priority hierarchy. Users will create a habit goal to measure time spent on tasks. As users complete their tasks, the app will track this completion and generate data for the user to visualize their habits. If used properly, tyme will aid in the difficult process of balancing work and leisure. We hope that tyme will serve as a useful tool to alleviate some of the stresses of time-management in our busy lives. 

### Scope
tyme is a web-based application that allows an individual user to track their tasks and create habits. It will combine Kanban work in progress (WIP) visualization with prioritization from the Eisenhower matrix for the tasks.

### Overview 
The following sections will break down the aspects of tyme and how this web-app will implement Kanban and the Eisenhower Matrix. 

***

## 2. Description
**Kanban**

- Kanban is a workflow management method designed to help you visualize your work, maximize efficiency, and be agile. The Eisenhower integrated Kanban board is basically divided into 4 quadrants: backlog, delegate, and decide and do. Kanban helps you visualize what there is to do and at the same time limits the amount of tasks you place in your "do-ing" column.

**Task(Eisenhower Decision Matrix)**

- **Do:** Important/Urgent quadrant are done immediately e.g. crises, deadlines, problems.

- **Decide:** Important/Not Urgent quadrant get a set end date  e.g. planning, projects.

- **Delegate:** Unimportant/Urgent quadrant
e.g. interruptions, meetings, errands.

- **Backlog:** All tasks user has inputted - Has no set deadline

**Habits**
- Tracks the consecutive hours/days/weeks in which the user has worked on tasks. Users will work towards an initial set habit goal.

**History**
- All tasks user has completed/failed

***

## 3. Requirements

<details open>
<summary>User Interface Requirements</summary>

**ID:UIR1 - _Landing Page_**
  - Description: Landing page is shown after navigating to URL.
  - Rationale: In order for user to see the page.
  - Dependency: None 

**ID:UIR4 _Sign Up Page_**
  - Description: The user can sign up using their full name and email.
  - Rationale: In order to create an account.
  - Dependency: UIR1

**ID:UIR5 - _Login Page_**
  - Description: The user can login using their email and password.
  - Rationale: In order to login to their account.
  - Dependency:  UIR1, UIR3

**ID:UIR6 - _Dashboard_**
  - Description: Dashboard will have the users tasks board components.
  - Rationale: Tasks are displayed for the user. 
  - Dependency: UIR1, UIR4

**ID:UIR7 - _Create Task Page_**
  - Description: The user can create a task with the task detail/description.
  - Rationale: Creating a task for users to complete.
  - Dependency: UIR1, UIR4

**ID:UIR8 - Habits Board Page_**
  - Description: To display the board of the users current habits.
  - Rationale: Habits are displayed for the user.
  - Dependency: UIR1, UIR4, UIR5, UIR6

**ID:UI9 - _History Page_**
  - Description: The user can see a list of their completed and uncompleted tasks.
  - Rationale: In order to see what the user has accomplished thus far.
  - Dependency: UIR1, UIR5, UIR6

**ID:UI10 - _Notification Tab_**
  - Description: The user can see a list of the tasks they created.
  - Rationale: In order to see what the user has posted.
  - Dependency: UIR1, UIR6

**ID:UIR11 - _Navigation Bar_**
  - Description: Navigation bar is shown for the user when logged in to access dashboard, existing boards, history, and settings.
  - Rationale: In order for the user to navigate. 
  - Dependency: UIR1, UIR4 
</details>

<details open> 
<summary>Functional Requirements</summary>

 **ID:FR1 - _User Signup_**
  - Description: User has the ability to create a user profile by signing up.
  - Rationale: In order for the user to register. 
  - Dependency: None

 **ID:FR2 - _User Login_**
  - Description: The user can login to access their account.
  - Rationale: In order for the user to login.
  - Dependency: FR1

 **ID:FR3 - _Create Tasks_**
  - Description: Creating task will redirect user to Add Task page to create the task with its detail.
  - Rationale: To create tasks of user.
  - Dependency: FR1, FR2

 **ID:FR4 - _Create Habits_**
  - Description: Creating habits will have a form the user to input the habit name. 
  - Rationale: To create habits of user. 
  - Dependency: FR1, FR2

 **ID:FR5 - _Modify Quadrant in Task Board_**
  - Description: The user has the ability to add or remove tasks in the eisenhower board.
  -  Rationale: To rearrange priority of Tasks
  - Dependency: FR1, FR3

 **ID:FR7- _Modify Habits in Habit Board_**
  - Description: The user has the ability to update their habit in the habit board.
  -  Rationale: To rearrange priority of Tasks
  - Dependency: FR1, FR4
</details> 

<details open> 
<summary>Non-Functional Requirements</summary>

**ID:NFR1 - Accessibility**
  - Description: The software is accessible for users of all backgrounds. The UI is simple and easy to use. 
  - Rationale: The system follows ARIA (Accessible Rich Internet Applications). It is accessible for users with varying capabilities.

**ID:NFR2 - Availability**
  - Description: New features will not affect current state of the software unless major release.
  - Rationale: The system’s functionality and services are available for use with all operations despite new features.

 **ID:NFR3 - Performance**
  - Description: The time a user interacts with the software's UI, the response should be instant. 
  - Rationale: The user experience needs to be smooth and seamles.

**ID:NFR4 - Security**
  - Description: The software is protected from unauthorized access to the system and its stored data.
  - Rationale: Outside users cannot access any functional component of the system.

**ID:NFR5 - Scalability**
  - Description: The system's attendancy limit should support up to 100+ users at a time.
  - Rationale:  The system must grow without negative influence on its performance.

</details> 

***

## 4. Overview

 **Landing Page**
 - Signup/Signin

 **Dashboard**
 - Board - Tasks
 - Board - Habits
 - Add/Remove Tasks
 - Add/View Habits
 - Settings
 - History

***

## 5. Technologies

**Front-End**
- React
- Redux
- HTML
- CSS
- JavaScript

**Back-End**
- Firebase

***

##  6. Diagrams
![tyme wireframe](https://github.com/Team8-Tyme/tyme/blob/master/diagrams/tyme-wireframe.png)

![tyme usecase](https://github.com/Team8-Tyme/tyme/blob/master/diagrams/usecase.png?raw=true)

![tyme classdiagram](https://github.com/Team8-Tyme/tyme/blob/master/diagrams/Class%20Diagram%20Tyme.png?raw=true)

![tyme sequence](https://github.com/Team8-Tyme/tyme/blob/master/diagrams/Sequence%20Diagram.png?raw=true)

***

##  7. Project Schedule
**Milestone 1** 
- Wiki Page
- Login/Registration Page
- Links to pages
- Template of Dashboard

**Milestone 2** 
- Landing Page
- Task Board component
- Settings (User info)
- Notifications 
- Functionality of components

**Milestone 3**
- Habit component
- History Page
- Reformatting & Stylization 


