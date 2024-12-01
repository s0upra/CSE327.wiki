

# Introduction : 


## 1.1 Purpose 

This document outlines the software requirements for a Company Management Website. The platform is designed to streamline company operations by managing projects, tasks, and employee performance, with distinct roles for the CEO (admin), managers, and employees. The system aims to facilitate project assignments, daily reporting, and provide data driven insights to enhance decision making and management.

## 1.2 Intended Audience
* Developers tasked with building the system.
* Quality Assurance (QA) professionals responsible for testing.
* Project Managers who will oversee the website’s development.
* Business stakeholders and leadership teams who will track the project's progress.

## 1.3 Intended Use
When a developer sees the SRS part then the developer can easily know about the project. Then they can decide in which part they need to focus more. If there is any scope of improvement then they try to add new features to it. They can also test this website to look after any error. Then they can fix that bug also. Admin, Manager and Employee can focus their work sector after knowing SRS. It is a basic guideline for staff.

## 1.4  Product Scope
* Assigning tasks and projects.
* Submission of daily reports by managers and employees.
* Role specific user profiles with access privileges.
* Performance statistics for both employees and managers.
* The objective is to create an efficient system that enhances task management and communication across the company.


## 1.5  Risk Definition 
* **Data Protection:** Preventing unauthorized access to sensitive data like project details and employee performance.
* **System Efficiency:** Ensuring smooth performance with multiple users working on the system simultaneously, without slowdowns.
* **Technical Risks:** We can face technical risk while implementing complex features and it may delay in time and increase costs. To overcome this, we must  go through assessments, code and collaborations.
* **Scope Creep:** It occurs if the owner of this company needs more features then it will take more effort and costs.
* **Resource Constraints:** We are creating this website after learning so many things and we are going to experiment all of those things. In that case, it could cause delays and lower quality. To handle this, we will keep open communication, use resources wisely, and have backup plans for shortages.




# Overall Description : 
Our 'Efficiency Edge' website is based on an Employee management system which helps companies to distribute tasks to the employee easily and also check their working progress. Here, basically Admin controls this website and tasks will be completed by manager and employee.



## 2.1  User classes and Characteristic 

### Admin :
* **Characteristics :** Admin has control of employees and managers management. It also has access to all platforms and functionalities.
* **Responsibilities :** Admin can assign tasks to managers and check what they have done.
* **Permissions :** Admin can create an account for managers and employees. S/he can update, delete managers' tasks. Admin can help and guide managers to complete their tasks.
* **Interaction :** Admin interacts with all areas of the system, ensuring smooth operation and effective management.

### Manager :
* **Characteristics :** Managers are responsible to complete all the tasks which are instructed by Admin.
* **Responsibilities :** They can manage their own tasks and also assign tasks for the employees.
* **Permissions :** They have the ability to manage their own tasks. They can view all tasks which are completed by employees. They can also help employees with their work.
* **Interaction :** Managers interact with employees about their progression of tasks.

### Employee :
* **Characteristics :** Managers can assign task to employees and see their progress of working.
* **Responsibilities :** They need to complete their task perfectly.
* **Permissions :** They can see their completed tasks. If any employee want to help other employee then s/he can do that.
* **Interaction :** Employee can interact with other employee. They directly report about their work to manager.

### Shared Characteristics :
* **Authentication :** All classes need to login in these website after that they can access this platform.
* **Task completeness :** Target of all classes is to complete their task properly within their due time.
* **Interaction :** All user classes interact with the platform's interface to perform their respective tasks.


## 2.2 User needs

* **Admin :** Admin has the full access of these system. S/he can assign task and see all the completed and in-completed tasks. Also, the admin can evaluate managers on the basis of the completed tasks performance.
* **Manager :** Manager will complete all the assigned tasks given from Admin. Manager completed their assign task by themselves and assign some tasks to employee and check their tasks that they have done it correctly or not.
* **Employee :** Employee firstly register their account and start doing their assigned tasks. They can track their progress.

## 2.3 Operating Environment 
Our website support browsing application. 
* Here we are going to use HTML, CSS for the front-end and JavaScript/PHP/Django for back-end. We also use MySQL for database system. We collect dataset from Kaggle.

## 2.4 Constraints 
* Our website is perfectly suitable for every(mobile and desktop) operating environment.
* We have constraint of time to complete these project.

## 2.5 Assumption 
* Here , we are using English Language because most of the people are familiar with it.
* Companies work will be more organized and have record of their task.
* Users have stable internet connection.
* Users have idea of using web browser.
* Admin can check performance of managers and employees.

# Requirements 

## 3.1 Functional Requirements 
* **Login as Admin :** Admin will have a specific login information(email & password), with that the admin will be able to login to the website.
* **Login as Manager :** The login information of the manager will be given by the admin. With the information provided by the admin, the manager will be able to login to the website.
* **Login as Employee :** Same goes for employee as well. The login information of the employee will be provided by the admin and with that information the employee will be able to log in to the website.
* **Functions for the Admin Panel :** There will be some specific functions that is only accessible by the “Admin”. Those are,
* **Personal Information:** Where the admin will be able to see and update their personal information.
* **Manager Information:** Where the admin will be able to see all the managers information.
* **Employee Information:** Where the admin will be able to see all the employees information.
* **Add Member:** Where the admin will be able to add members with the specific position(Ex. Manager or Employee).
* **Assign Task to Manager:** Where the admin will assign some tasks to the manager.
* **Manager Evaluation:** Where the admin will evaluate the manager on the basis of the given tasks performance.
* **Functions for the Manager Panel :** There are some specific functions for managers to. Where the manager will access the facilities. Those are,
* **Personal Information:** Here the manager will be able to see their personal information and update them.
* **Employee Information:** Here the manager will be able to see the employee’s information who works under him.
* **Assign Tasks to Employee:** Here the manager will be able to pass the assigned tasks(Given by the admin) to a specific employee under him.
* **Employee Evaluation:** Here the manager will be able to evaluate the employee on the basis of the given tasks.
* **Functions for the Employee Panel :** In the employee panel there are some functions. Those are,
* **Personal Information:** Here the employee will be able to see and update their personal information.
* **Assigned Tasks:** Here there will be a checklist where the assigned task will be present. The employee will complete the tasks and give an update in the checklist like (TO-DO List).
* **Additional Function :** Here we are planning to add another additional function named “Assigned Tasks”. This function will be accessible for all the members of the website.
The admin will be able to see the updates of the assigned tasks given to the managers. By looking after the updates of the tasks, the admin will be able to evaluate them in the Manager Evaluation.
The manager will be able to see the updates of the assigned tasks given to the employees and evaluate them in the Employee Evaluation section.
The employee already has a function called Assigned Tasks.



## 3.2 Non-Functional requirements 

Non-functional requirements are as important as the Functional Requirements. In “Functional Requirements” we have seen the functions that are important and required for the website. But still there are some requirements that are important as an user or as an organizer.
The website application is mainly based on a company where the admin can control the whole company, who has the whole access of the website and who can control the information of the stuffs and assign the tasks to the manager and ultimately evaluate the results. So, for this, there are some requirements:
* **Performance :** As a website, the performance matters to an User of the website. Cause the performance of the website, make the work fluent and easier. The response time should be less than 1sec. The accuracy should be maintained. Cause the time complexity and quality maintenance is very important for the user. These performance is important for all types of the user including Admin, Manager and Employee.
* **Safety :** The safety is very important. The personal information of the user is designed to show to the specific panel , this criteria should be fulfilled. The username and the password is a personal information, that information should be kept safe. Also the every website or web applications has a tons of data. So, the safety of the data must be ensured.
* **Security :** Talking about the online platform, security is the main thing to think about. Security is very important. Only the user and the developing or IT should log in to the user’s profile (Obviously with the permission of the user). The security system should be maintained properly. The data is a factor here to keep safe, so data security is very important. Secured website is much more organized and safe to use.
* **Quality :** By making sure of the performance, safety issue and also the security part, the quality of the website application increases. A good quality is maintained with the safety and security of the website. The performance of the web application plays a huge role to maintain the quality. The quality of the web application is measured by different aspects of the website including the fluent and clean backend, a beautiful and organized frontend and the proper arrangement of the dataset. Also the web application should be easier to use for every user. By maintaining and arranging these terms, we can say the quality of the website is good.






