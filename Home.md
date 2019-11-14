# TYME
![tyme wireframe](https://github.com/Team8-Tyme/tyme/blob/master/diagrams/time-wireframe.png)

![tyme classdiagram](https://github.com/Team8-Tyme/tyme/blob/master/diagrams/tyme-classdiagram.png?raw=true)

## Navigation
[1. Introduction](https://github.com/Team8-Tyme/tyme/wiki#1-introduction)

[2. Description](https://github.com/Team8-Tyme/tyme/wiki#2-description)

[3. Requirements](https://github.com/Team8-Tyme/tyme/wiki#3-requirements)

[4. Overview](https://github.com/Team8-Tyme/tyme/wiki#4-overview)

[5. Technologies](https://github.com/Team8-Tyme/tyme/wiki#5-technologies)

[6. Prioritization](https://github.com/Team8-Tyme/tyme/wiki#6-prioritization)
## 1. Introduction
### Purpose
The purpose of this document is to provide a detailed description of the web-based app tyme. Tyme is a productivity app designed to track the habits of users through task management and prioritization. Users will have the ability to add tasks and organize them based on a priority hierarchy. Users will create a habit goal to measure time spent on tasks. As users complete their tasks, the app will track this completion and generate data for the user to visualize their habits. If used properly, tyme will aid in the difficult process of balancing work and leisure. We hope that tyme will serve as a useful tool to alleviate some of the stresses of time-management in our busy lives. 

### Scope
tyme is a web-based application that allows an individual user to track their tasks and create habits. It will combine Kanban work in progress (WIP) visualization with prioritization from the Eisenhower matrix for the tasks.

### Overview 
The following sections will break down the aspects of tyme and how this web-app will implement Kanban and the Eisenhower Matrix. 

## 2. Description
**Kanban**

- Kanban is a workflow management method designed to help you visualize your work, maximize efficiency, and be agile. The Eisenhower integrated Kanban board is basically divided into 4 quadrants: backlog, delegate, and decide and do. Kanban helps you visualize what there is to do and at the same time limits the amount of tasks you place in your "do-ing" column.

**Eisenhower Decision Matrix**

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
  - Description: Landing page is shown after naviagting to URL.
  - Rationale: In order for user to see the page.
  - Dependency: None 

**ID:UIR2 - _Home Page_**
  - Description: The user can navigate to the home page to see dashboard of tasks and habits. 
  - Rationale: In order to see tasks and habits.
  - Dependency: UIR1

**ID:UIR3 _Sign Up Page_**
  - Description: The user can sign up using their full name and email.
  - Rationale: In order to create an account.
  - Dependency: UIR1

**ID:UIR4 - _Login Page_**
  - Description: The user can login using their email and password.
  - Rationale: In order to login to their account.
  - Dependency:  UIR1, UIR3

**ID:UIR5 - _Dashboard_**
  - Description: Dashboard will have the users tasks and habits in two separate components.
  - Rationale: Tasks and habits are displayed for the user. 
  - Dependency: UIR1, UIR4

**ID:UIR6 - _Create Task Page_**
  - Description: The user can create a task with the task detail/description.
  - Rationale: Creating a task for users to complete
  - Dependency: UIR1, UIR4

**ID:UIR7 - _Existing Boards Page_**
  - Description: To display previous boards and current boards.
  - Rationale: In order for user to see previous boards for different purposes.
  - Dependency: UIR1, UIR4, UIR5, UIR6

**ID:UI8 - _History Page_**
  - Description: The user can see a list of their completed and uncompleted tasks.
  - Rationale: In order to see what the user has accomplished thus far.
  - Dependency: UIR1, UIR5, UIR6

**ID:UI9 - _Notification Tab_**
  - Description: The can see a list of the tasks they created.
  - Rationale: In order to see what the user has posted.
  - Dependency: UIR1, UIR6


**ID:UIR10 - _Navigation Bar_**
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
  - Description: Creating task from backlog quadrant will redirect user to Add Task page to create the task with its detail.
  - Rationale: To create tasks of user.
  - Dependency: FR1, FR2

 **ID:FR4 - _Create Habits_**
  - Description: Creating habits will have a modal for the user to input the habit name and target number of hours/days/weeks 
  - Rationale: To create habits of user. 
  - Dependency: FR1, FR2

 **ID:FR5 - _Modify Quadrant in Task Board_**
  - Description: The user has the ability to add or remove tasks in the eisenhower board.
  -  Rationale: To rearrange priority of Tasks
  - Dependency: FR1, FR3

 **ID:FR7- _Modify Habits in Habit Board_**
  - Description: The user has the ability to update their habitin the habit board.
  -  Rationale: To rearrange priority of Tasks
  - Dependency: FR1, FR4
</details> 

## 4. Overview

 **Landing Page**
 - Signup/Signin

 **Dashboard**
 - Board - Tasks
 - Board - Habits

 **Board Components**
 - Add/Remove Tasks
 - Add/Remove Habits
 - Settings
 - Completed/failed tasks

## 5. Technologies

**Front-End**
- React
- Redux
- HTML
- CSS
- JavaScript

**Back-End**
- Firebase


##  6. Prioritization

**Methodology** 

- Prioritization is dependent on the order of functionality of the tyme web application, as well as inter-dependancy of components. In order to access the application, signup/login is essential, and so these functions are of high priority. The board/task/habit components are the core of the application, and so these functions are also of high priority. Based on order and co-dependency, a prioritization chart can be formed: 

![](https://i.imgur.com/46FUcOd.png)

