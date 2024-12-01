### GitHub Wiki Page Content for Admin Pages

---

#### 1. **Admin Dashboard**

This page provides an overview of the organization's key metrics. It displays the following statistics:

- **Total Departments**: The total number of departments in the organization.
- **Total Employees**: The total number of employees registered in the system.
- **Total Tasks**: The total number of tasks assigned.
- **Completed Tasks**: The number of tasks that have been marked as completed.
- **In-progress Tasks**: The number of tasks currently in progress.

##### Code Overview:

```php
<?php
    // Fetching counts for departments, employees, tasks, and task statuses
    $dept = "SELECT COUNT(*) as total_dept FROM DEPARTMENT";
    $emp = "SELECT COUNT(*) as total_emp FROM EMPLOYEE";
    $task = "SELECT COUNT(*) as total_task FROM TASK";
    $completedTask = "SELECT COUNT(*) as total_completed_task FROM TASK_STATUS WHERE task_status = 'Completed'";
    $inprogressTask = "SELECT COUNT(*) as total_inprogress_task FROM TASK_STATUS WHERE task_status = 'In Progress'";
?>
```

**How it works:**

1. The dashboard pulls data from the database using SQL queries.
2. It displays this data in cards that represent departments, employees, tasks, and task statuses.

---

#### 2. **Add Employee Page**

This page allows the admin to add new employees to the system. The form requires the following details:
- **Employee Name**
- **Employee Email**
- **Employee Phone**
- **Employee Gender**
- **Department Name** (fetched dynamically from the database)
- **Password** (with a confirmation field)

##### Code Overview:

```php
<form action="../php/process.php" method="post">
    <label for="emp_name">Employee Name:</label>
    <input type="text" name="emp_name" required />
    
    <label for="emp_email">Employee Email:</label>
    <input type="email" name="emp_email" required />
    
    <label for="emp_phone">Employee Contact Number:</label>
    <input type="number" name="emp_phone" required />
    
    <label for="emp_gender">Employee Gender:</label>
    <select name="emp_gender" required>
        <option value="male">Male</option>
        <option value="female">Female</option>
        <option value="other">Other</option>
    </select>
    
    <label for="dept_name">Department Name:</label>
    <select name="dept_name" required>
        <!-- Department options are dynamically generated -->
    </select>
    
    <label for="emp_pass">Password:</label>
    <input type="password" name="emp_pass" required />
    
    <label for="emp_c_pass">Confirm Password:</label>
    <input type="password" name="emp_c_pass" required />
    
    <button type="submit" name="addEmployee">Add</button>
</form>
```

**How it works:**

- The admin selects employee details, including department and gender.
- The form submits to a processing script to store the new employee in the database.

---

#### 3. **Employee Payment Page**

This page enables the admin to manage and process employee payments. It displays a table with the following columns:

- **Employee Name**
- **Department**
- **Email**
- **Bank Account**
- **Payment Status** (Paid / Not Paid)
- **Action** (Button to process payment)

##### Code Overview:

```php
<?php
    // SQL query to fetch employee payment details
    $sql = "SELECT E.emp_id, E.emp_name, E.emp_email, E.bank_account_number, D.dept_name, E.paid_for_month 
            FROM EMPLOYEE E 
            JOIN DEPARTMENT D ON E.dept_id = D.dept_id";
?>
```

**How it works:**

- The admin can view the payment status for each employee.
- The **Pay** button (if not already paid) triggers an AJAX request to process the payment for the employee.

---

#### 4. **Admin Sidebar**

The sidebar includes a navigation menu with the following sections:
- **Dashboard**: Link to the admin dashboard.
- **Department**: Link to manage departments.
- **Employee**: Link to manage employees.
- **Task**: Link to manage tasks.
- **Task Status**: Link to view task statuses.
- **Task Report**: Link to generate task reports.
- **Employee Payment**: Link to manage employee payments.
- **Logout**: Link to log out of the system.

##### Code Overview:

```php
<nav class="navigation">
    <ul>
        <li><a href="adminDashboard.php">Dashboard</a></li>
        <li><a href="adminDepartment.php">Department</a></li>
        <li><a href="adminEmployee.php">Employee</a></li>
        <li><a href="adminTask.php">Task</a></li>
        <li><a href="adminTaskStatus.php">Task Status</a></li>
        <li><a href="adminTaskReport.php">Task Report</a></li>
        <li><a href="adminPayment.php">Employee Payment</a></li>
        <li><a href="logout.php">Log Out</a></li>
    </ul>
</nav>
```

**How it works:**

- Each list item represents a link to a different page within the admin interface.

---

#### 5. **Admin Topbar**

The topbar includes:
- **Search Bar**: Allows the admin to search for specific items.
- **Profile Section**: Displays the admin's profile picture and name.

##### Code Overview:

```php
<div class="topbar">
    <div class="toggle"><i class="fa-solid fa-bars"></i></div>
    <div class="search"><input type="search" placeholder="Search here..."></div>
    <div class="profile">
        <img src="../images/'.$gender.'.png" alt="Admin">
        <span>'.$name.'</span>
    </div>
</div>
```

**How it works:**

- The admin's name and profile picture are displayed dynamically from session variables.
- A search bar is provided to search through different admin resources.

---

### Conclusion

This guide outlines the main pages of the admin interface, explaining how the code works and what functionality each page provides. The pages are structured with PHP and HTML to manage key admin tasks such as managing employees, tasks, and payments.