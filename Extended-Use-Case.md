# Title : Sign up and login 

## Actor : Admin, Manager, Employee 

### Senario:
1. Actors can sign up for their account if they don't have it.  They need to enter their name, job_id , email, contact, create password , confirm password. If they already have an account then they can directly join by login  throw their job_id and password.  
2. Users can see the signup and login button in the same page.
3. If users give correct job_id and password then they get access to their dashboard. 

### Precondition:
1. The system must be active.
2. Actors must have internet access.
3. Admin has full access to the whole system.

### Postcondition:
1. Actors get an account.
2. They can log in and use the system and complete their tasks.

### Exception:
1. If the login information is wrong, actors can’t get chance to login and are told to try again.
2. If signup information is wrong, actors are told to fix it.
3. If the system is down, actors can’t register or log in. They need to wait for some time.
4. Too many server requests are not controllable for the server.


# Title : Logout

## Actor : Admin, Manager, Employee

### Scenario:
1. After completing actors work, actors can click on logout button.
2. After clicking logout button, actors will see index part in front of their screens.

### Precondition:
1. The system must be active.
2. Actors must have internet access.

### Postcondition:
* Actors logout their id.

### Exception:
1. If the system is down, actors some time can’t logout properly.
2. Too many server requests are not controllable for the server.



# Title : Employee Evaluation

## Actor : Employee, Manager, Admin

### Scenario:
1. Employee has a unique portal, which is designed for the employee to get the information of the assigned tasks.
2. The actor has a task management window where the actor can keep the record of the assigned tasks. The assigned tasks will be provided by the manager which is one of the actors of the project.
3. The evaluation process is based on the performance of the employees.
4. Employee can not evaluate. The manager or the admin can evaluate the performance of the employees, and more over the manager.
5. So the admin (actor) has the supreme power in the evaluation system of the project.

### Precondition:
1. The system must be active.
2. Actors must have internet access.
3. Employee can only check on the assigned tasks which were given by the manager.
4. Manager must need to assign tasks to the employees, so that the employees can see the updates and the assigned tasks.
5. Manager can evaluate the employees on the basis of their performance.
6. The admin can directly evaluate the employees  and also can evaluate the managers performance.

### Postcondition:
1. The actors get a window with the assigned tasks.
2. They can log in and use the system and complete their tasks.
3. Evaluation is not done by the actor(Employee). Either it is done by the Manager or it can be done by the Admin.
4. Evaluation is important for the payment system and also the increment system, that’s why the evaluation is the most critically designed.

### Exception:
1. If the login information of the actor is wrong they can not get the access to the employee portal.
2. If the login system is okay with no exception, then the employee portal will appear otherwise the actor need to double check on the log in system.
3. The portal should contain assigned tasks, but only if the manager assigned any tasks to the actor. If no tasks are assigned then the assigned tasks portal won’t show anything.
4. The Admin should assigned the tasks to the manager, and the manager should distribute those tasks to the employees, after completing those tasks the evaluation part begins. So, if the tasks are not assigned the evaluation part won’t work.
5. The actors should have logged in to their own portal or own part of the website, to run the process properly.
6. Too many server requests are not controllable for the server. 

# Title : User Information

## Actor : Employee, Manager, Admin

### Scenario:
1. Employee has a unique portal, which is designed for the employee to get the information of the assigned tasks.
2. Manager has their own portal where they have their informations.
3. Admin or CEO has their own information.
4. The actor has their information, which includes their personal information and also the bank details where the employee get paid.

### Precondition:
1. The system must be active.
2. Actors must have internet access.
3. The employee information is saved in the data server, that will work for all the informative work, like payment system.
4. The informations of the actors will be saved in the dataserver and the admin can acess all the informations.
5. The manager can access the informations of the employees who are assigned with them.
6. The actor can only access their personal informations.

### Postcondition:
1. They can log in and can update the information of themselves.
2. The information are accessible by the employee and also the manager and admin.

### Exception:
1. If the login information of the actor is wrong they can not get the access to the employee portal.
2. If the login system is okay with no exception, then the employee portal will appear otherwise the actor need to double check on the log in system.
3. Too many server requests are not controllable for the server.

# Title : Payment

## Actor : Admin, Manager, Employee

### Scenario:
1. Admin, Manager and Employee will get their salaries from their company. Admin have power to give increment. Official bills also sent to admin, manager and employee’s account.
2. Users can see their salary and other bills which is sent from his/her company

### Precondition:
1. User must have an official bank account.
2. Official bills must be submitted to their company with proper documents.
3. Employee, admin and manager need to do office regularly and complete their task properly to get salary.
4. Staffs need to submit few blank check of their account. If they do any work which is harmful for company then company take action with that check.

### Postcondition:
* If all categories of staff completed their task properly then they will get salaries and bills through their account.

### Exception:
1. If staff’s not work properly s/he don't get proper salary .
2. Official bills won’t provide if staffs won’t provide proper documents.
3. Staffs need to inform office before three months of leaving his job otherwise company can deduct three months of salary from his pension fund.


# Title : Add Members

## Actor : Admin, Manager

### Scenario:
* Admin can add both employee and manager but manager can only add employee in this website.

### Precondition:
1. System must be active.
2. Actors and employee must need to have an id so that admin can add member.
3. Actor can categorise staff through employee evaluation and add them.

### Postcondition:
1. Add members are shown.
2. Add members are categorise according to their expertise.

### Exception:
1. If staff id is wrong then actor can’t add .
2. If a staff left his/her job then his/her id will be closed.


# Title : Assign Task

## Actor : Admin, Manager

### Scenario:

* The admin and the managers want to assign the tasks to the employee. So that on the basis of their task’s completion and task’s update, the evaluations of the task.
* On the assigned task will be shown in the employee panel.

### Precondition:
* User must need to have a proper account.
* The admin can only assign task to the employee using the function.
* The employee will be able to see the assigned task which are assigned by the admin or manager.

### Postcondition:
* If all the criteria are fulfilled, then the function will work and will work dynamically.

### Exception:
* If there is no employee assigned in the web application the assigned task won’t work.
* If there are no task assigned by the admin or the manager, then the assigned task function of the employee panel will not work, and it will remain empty.



# Title : Notice

## Actor : Admin, Manager, Employee

### Scenario:
* All the users of the web application will be notified if any kind of notice is given by any of the admins.
* The notification part will be like a contact system in the whole web application.

### Precondition:
* User must have an account, and the account should be valid.
* Only the admins can give the notification.
* The employees can only get the notifications but for their contact part they can’t use the notice function.

### Postcondition:
* All the users of the website will notify if only one of the admins give a notice.

### Exception:
* If the admin is not notifying everyone present in the web application. Cause managers and Employees can not notify using the notice function.








