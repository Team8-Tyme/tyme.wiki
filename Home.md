# TYME

## Navigation
[1. Introduction](https://github.com/Team8-Tyme/tyme/wiki#1-introduction)

[2. Description](https://github.com/Team8-Tyme/tyme/wiki#2-description)

[3. Requirements](https://github.com/Team8-Tyme/tyme/wiki#3-requirements)

[4. Overview](https://github.com/Team8-Tyme/tyme/wiki#4-overview)

[5. Technologies](https://github.com/Team8-Tyme/tyme/wiki#5-technologies)

[6. Prioritization](https://github.com/Team8-Tyme/tyme/wiki#6-prioritization)
## 1. Introduction
### Purpose
The purpose of this document is to provide a detailed description of the web-based app tyme. The objective of this application is to help users organize their daily tasks. It will illustrate the specifications and requirements for the clients and serve as reference document for the developers.

### Scope
tyme is a web-based application that allows an individual user to track their tasks and create habits. It will combine Kanban work in progress (WIP) visualization with prioritization from the Eisenhower matrix for the tasks.

### Overview 
The following sections will break down the aspects of tyme and how this web-app will implement Kanban and the Eisenhower Matrix. 

## 2. Description
**Kanban**

* Kanban is a workflow management method designed to help you visualize your work, maximize efficiency, and be agile. The Eisenhower integrated Kanban board is basically divided into 4 quadrants: backlog, delegate, and decide and do. Kanban helps you visualize what there is to do and at the same time limits the amount of tasks you place in your "do-ing" column. 

**Eisenhower Decision Matrix**

* **Do:** Important/Urgent quadrant are done immediately e.g. crises, deadlines, problems.  – HIGH PRIORITY

* **Decide:** Important/Not Urgent quadrant get a set end date  e.g. planning, projects. – MEDIUM PRIORITY

* **Delegate:** Unimportant/Urgent quadrant
e.g. interruptions, meetings, errands. - LOW PRIORITY

* **Backlog:** All tasks user has inputted

**Habits**
* Tacks the consecutive days in which the user has done an habit

## 3. Requirements
**User Interface Requirements**

 _**Landing Page**_
 * Sign In/Sign Up
    - Navigation to the URL, the initial (landing) page will be shown 

 _**Dashboard**_
  - Users will be directed to dashboard to add tasks or habits
  - The page will have the have the users tasks board and habit component information.
    - The task board will be in quadrants labeled: Do, Decide, Delegate, and Backlog. 
    - The habit board will contain a target amount of days the user wants to keep up a habit. 

_**Create Tasks**_
 - Create the tasks in the Backlog quadrant and will be allowed to drag into the other quadrants. 

_**Create Habits**_
 - Creating habits will have a modal for the user to input the habit name and target of days. 

 _**Navigation Bar**_
   - At the top of the page, the navigation bar has login, sign up, or the option to go to the dashboard. 
   - At the left-side of the page, the side-menu bar contains the board, settings, and user profile icons. 

 _**Signup Page**_
 - The user is allowed to create an account using their full name, email, and password. 

_**Login Page**_
 - The user is allowed to login with their email and password they registered with.

_**Board Page**_
 - The user is able see the current board of tasks that are in progress and past boards.

_**Settings**_
 * Notification Manager
 * Customization 

## 4. Overview

 **Landing Page**
 * Signup/Signin

 **Dashboard**
 * Board - Tasks
 * Board - Habits
 

 **Board Component**
 * Add/Remove Tasks
 * Add/Remove Habits
 * Settings

## 5. Technologies

**Front-End**
* React
* Redux
* HTML
* CSS
* JavaScript

**Back-End**
* Google API 
* Firebase

## 6. Prioritization
### Requirement Priority 
Priority is based on the complexity of features; the tasks and habit features require the greatest resources and thus priority is placed on their implementation. In terms of cost-value requirement priority is as follows: 

Requirement | Cost-Value Rank
----------- | ---------------
Habit-Tracker | 1
Add/Remove Tasks | 2