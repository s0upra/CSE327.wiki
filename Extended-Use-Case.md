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


