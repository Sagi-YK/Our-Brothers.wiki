# Our Use Case Templets

## _**Use case number 1 – create new projects**_


**Name:** create new projects

**Brief description:** when a user want to create a new project he should be able to click the "create new project" button

**Actors:** user, administrator

**Basic flow:**
1. the user press on the "create new project" button
2.the system will display the new project form.
3. the user fill the from and press the "submit" button
4. the system will add the  waiting for approval project to the database
5.the system will send a notification to the administrators for approval.
6. after pressing the "submit" button the system will come back to main screen

**Alternative flow:**
1.	If the user wants to create a new project and he is not registered\logged in to the system, he will have to register\ log in the system authenticates the user and start a session.
2.	If the user enters wrong username or password the system informs the user.
3.	When the user details are corrects, we go back to stage 5 in the basic flow.

**Post – conditions:**
1.	The administrators will get a notification for approve the project.
2.	The project appears at the project's approval screen.









## _**Use case number 2 – join to projects**_


**Name:** join to projects

**Brief description:** when a user wants to join to a project he should be able to click the "join project" button

**Actors:** user

**Basic flow:**
1. the user press on the "view projects" button
2.the system will display all the existing projects page.
3. the user choose his desire project.
4. the system will update the database
5. the system updates the statistics.

**Alternative flow:**
1.	If the user wants to join a  project and he is not registered\logged in to the system, he will have to register\ log in the system authenticates the user and start a session.
2.	If the user enters wrong username or password the system informs the user.
3.	When the user details are corrects, we go back to stage 2 in the basic flow.

**Post – conditions:**
1.	the user has successfully joined to project.










## _**Use case number 3 – view statistics**_


**Name:** view statistics

**Brief description:** when the administrators want to view statistics, he should be able to click the " View statistics " button.

**Actors:** administrator

**Pre-conditions:** the actor must be administrator.

**Basic flow:**
1. the administrator press on the "view statistics " button.
2. the system will bring the statistics form the database.
2. the system will display the statistics page.

**Post – conditions:**
1.	the user has successfully joined to project.




