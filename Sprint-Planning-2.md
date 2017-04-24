**Number of the Sprint**: 1

**Start Date**: 08/04/2017

**End Date**: 22/04/2017

**Duration**: Two Weeks.

**Planned Points**: 43

**Added Points**: 0

**Total Points**: 43

-------
[1. Roles](#1-roles)

[2. Pairing](#2-pairing)

[3. Stories Planning](#3-stories-planning)

[3. Sprint Histories](#3-sprint-histories)

-------

## 1. Roles

![Remotos]()

## 2. Pairing

![Remotos]()

## 3. Stories Planning

In this sprint, the stories were defined using the same method that was used on sprint 1. Some stories ceased to exist, like "US18-EditTheory" and "US19-DeleteTheory". This happened because we planned those stories without knowing that _Django_ already provides an administrator page. 

Other stories were replanned, like "US22-DeleteThread", which was planned as an administrator activity, and became a User activity.

Lastly, some stories were created. "US33-LockThread", which enables the system administrator to lock a thread, and "US35-FilterExercises", which enables users to filter the exercises exhibition by difficulty.

## 4. Sprint Stories  


**US02** - I, an user, want to edit my personal data keep to my information up to date.

**Tasks**:  
- Create an edit profile page.

- Show personal data using information from database.

- Make first name, user image and password editable.

- Validate fields.

- Update database.

**Points**: 5  
**Rsponsible**: Roger Lenke and Hugo Alves.

-----------  

**US03** - I, as an user, want to reset my password, to my account after losing it.

**Tasks**:  
- Create password recovery page.

- Send recovery email.

- Create password change page.

- Validate password field.

- Update database.


**Points**: 5  
**Responsible**: Allan Nobre and João Paulo.

----------

**US06** - I, as an user, wish view my dashboard, to enjoy the plataform features.

**Tasks** :  
- Choose and apply template.

- Verify if user is logged.

- Define informations that the user will see.

- Link all pages to the dashboard.

**Points**: 5  
**Responsible**: Allan Nobre and João Paulo.

----------


**US09** - I, as an user, want to view my own profile and the profile of other users to access my and their personal data.

**Tasks**:  
- Create user profile page.

- Load page with data from database.

**Points**: 2   
**Responsible**: Roger Lenke and Hugo Alves.

----------


**US10** - I, as an user, want to submit exercises to be evaluated about my solutions.

**Tasks**:  
- Create an interface with the Hackerrank API.

- Create the database structure to save the number of submissions.

- Increment the number of submissions after each submission.

**Points** : 13
**Responsible**: Ronyell Henrique and Kairon Velozo.

----------

**US20** - I, as an user, want to create a new thread to ask questions.

**Tasks**:  
- Verify if the user is logged.

- Create the forum structure.

- Add page to thread creation.

- Add page to show all threads.

- Create thread page.

- Show threadto all users.

**Points**: 13   
**Responsible**: Thiago Freire and Igor Gabriel.