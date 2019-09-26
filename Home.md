# TYME
![tyme](https://github.com/Team8-Tyme/tyme/blob/master/wireframe/tyme-wireframe.png)

## Navigation
[1. Introduction](https://github.com/Team8-Tyme/tyme/wiki#1-introduction)

[2. Description](https://github.com/Team8-Tyme/tyme/wiki#2-description)

[3. Requirements](https://github.com/Team8-Tyme/tyme/wiki#3-requirements)

[4. Overview](https://github.com/Team8-Tyme/tyme/wiki#4-overview)

[5. Technologies](https://github.com/Team8-Tyme/tyme/wiki#5-technologies)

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

                                                             //ROW 14 -- FIXED GRAMMAR/PHRASING

**Eisenhower Decision Matrix**

- **Do:** Important/Urgent quadrant are done immediately e.g. crises, deadlines, problems.  – HIGH PRIORITY

- **Decide:** Important/Not Urgent quadrant get a set end date  e.g. planning, projects. – MEDIUM PRIORITY

- **Delegate:** Unimportant/Urgent quadrant
e.g. interruptions, meetings, errands. - LOW PRIORITY

- **Backlog:** All tasks user has inputted - Has no set deadline

**Habits**
- Tracks the consecutive hours/days/weeks in which the user has worked on tasks. Users will work towards an initial set habit goal.                                        //ROW 6

**History**
- All tasks user has completed/failed                          //ROW 4

***

## 3. Requirements
**Functional Requirements**

 **ID:FR1: _Landing Page_**
 * Sign In/Sign Up
    - Initial page (Sign Up Page) will be shown and will link to log in if user has an account

 **ID:FR2: _Dashboard_**
  - Users will be directed to dashboard to add tasks or habits
  - The page will have the have the users tasks board and habit component information.
    - The task board will be in quadrants labeled: Do, Decide, Delegate, and Backlog. 
    - The habit board will contain a target amount of days the user wants to keep up a habit. 
  - History page will be available for completed/failed tasks  

 **ID:FR3: _Create Tasks_**
 - Creating task will redirect user to Add Task page to create the task with its detail  

 **ID:FR4: _Create Habits_**
 - Creating habits will have a modal for the user to input the habit name and target number of hours/days/weeks. 

 **ID:FR5: _Navigation Bar_**
   - At the top of the page, the navigation bar has logout, or the option to go to the dashboard. 
   - At the left-side of the page, the side-menu bar contains the board, settings for user, and history of tasks.

 **ID:FR6: _Signup Page_**
 - The user is allowed to create an account using their full name, email, and password. 

 **ID:FR7: _Login Page_**
 - The user is allowed to login with their email and password they registered with.

 **ID:FR8: _Board Page_**
 - The user is able see the current board of tasks that are in progress and previous boards.

 **ID:FR9: _Task Detail Page_**
 - The user is able see the current board of tasks that are in progress and history.

 **ID:FR10: _Settings_**
 - User profile      //ROW 7

## 4. Overview

 **Landing Page**
 - Signup/Signin

 **Dashboard**
 - Board - Tasks
 - Board - Habits
 - History
 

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
- Google API 
- Firebase
