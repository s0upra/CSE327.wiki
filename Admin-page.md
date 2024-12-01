---

# Admin Pages

This section covers the core functionalities available to the admin in the Company Management System. It provides functionalities for managing departments, employees, tasks, and employee payments. Each of these features is explained below with accompanying code snippets for each page.

---

## **Table of Contents**
1. [[Admin Sidebar](https://chatgpt.com/c/674ca9f3-c414-800b-8919-37f0e63fae7d#admin-sidebar)](#admin-sidebar)
2. [[Admin Topbar](https://chatgpt.com/c/674ca9f3-c414-800b-8919-37f0e63fae7d#admin-topbar)](#admin-topbar)
3. [[Add Employee](https://chatgpt.com/c/674ca9f3-c414-800b-8919-37f0e63fae7d#add-employee)](#add-employee)
4. [[Admin Dashboard](https://chatgpt.com/c/674ca9f3-c414-800b-8919-37f0e63fae7d#admin-dashboard)](#admin-dashboard)
5. [[Employee Payment Management](https://chatgpt.com/c/674ca9f3-c414-800b-8919-37f0e63fae7d#employee-payment-management)](#employee-payment-management)

---

## **Admin Sidebar**

The sidebar is a navigation element that provides quick access to various sections of the admin panel, such as the dashboard, department management, employee management, task management, and payment management.

**Description:**
- It uses `<ul>` and `<li>` HTML elements to create navigation links.
- Icons and titles are used to label each section clearly for easy navigation.
- It also includes a logout option to sign out from the admin panel.

### Code:

```php
<?php 
    echo '<nav class="navigation">
            <ul>
                <li>
                    <a href="adminDashboard.php">
                        <span class="icon"><img src="../images/logo-icon.png" alt="logo"></span>
                        <span class="title">Efficiency Edge</span>
                    </a>
                </li>
                <li>
                    <a href="adminDashboard.php">
                        <span class="icon"><i class="fas fa-home"></i></span>
                        <span class="title">Dashboard</span>
                    </a>
                </li>
                <li>
                    <a href="adminDepartment.php">
                        <span class="icon"><i class="fa-solid fa-building"></i></span>
                        <span class="title">Department</span>
                    </a>
                </li>
                <li>
                    <a href="adminEmployee.php">
                        <span class="icon"><i class="fa-solid fa-user"></i></span>
                        <span class="title">Employee</span>
                    </a>
                </li>
                <li>
                    <a href="adminTask.php">
                        <span class="icon"><i class="fas fa-tasks"></i></span>
                        <span class="title">Task</span>
                    </a>
                </li>
                <li>
                    <a href="adminTaskStatus.php">
                        <span class="icon"><i class="fa-solid fa-bars-progress"></i></span>
                        <span class="title">Task Status</span>
                    </a>
                </li>
                <li>
                    <a href="adminTaskReport.php">
                        <span class="icon"><i class="fa-solid fa-database"></i></span>
                        <span class="title">Task Report</span>
                    </a>
                </li>
                <li>
                    <a href="adminPayment.php">
                        <span class="icon"><i class="fa-solid fa-money-bill"></i></span>
                        <span class="title">Employee Payment</span>
                    </a>
                </li>
                <li>
                    <a href="logout.php">
                        <span class="icon"><i class="fas fa-sign-out-alt"></i></span>
                        <span class="title">Log Out</span>
                    </a>    
                </li>  
            </ul>
        </nav>';
?>
```

---

## **Admin Topbar**

The topbar displays the admin’s profile image, name, and a search bar for easy access. The topbar also includes a toggle to collapse/expand the sidebar.

**Description:**
- It features a search bar for quickly searching through the system.
- Displays the admin's profile image based on the session information.

### Code:

```php
<?php 
    echo '<div class="topbar">
            <div class="toggle">
                <i class="fa-solid fa-bars"></i>
            </div>
            <div class="search">
                <label>
                    <input type="search" placeholder=" Search here... ">
                    <i class="fa-solid fa-magnifying-glass"></i>
                </label>    
            </div>
            <!-- admin img -->
            <div class="profile">
                <div class="admin">
                    <img src="../images/'.$gender.'.png" alt="Admin">
                </div>
                <div class="admin_name">
                    <span>'.$name.'</span>
                </div>
            </div>
        </div>';
?>
```

---

## **Add Employee**

This page allows the admin to add new employees by providing the necessary details, such as name, email, phone number, gender, department, and password.

**Description:**
- The form collects details like employee name, email, gender, phone, department, and password.
- The departments are dynamically loaded from the database to ensure that the employee is added to the correct department.
- There is also a validation function (not shown here) that ensures all fields are filled correctly before submitting the form.

### Code:

```php
<!DOCTYPE html>
<html lang="en">

<head>
    <?php
        $pageTitle = "Add Employee"; 
        $cssFileName = "../css/admin.css";
        include "../head.php"; 
    ?> 
    <link rel="stylesheet" href="../css/sidebar.css">
    <link rel="stylesheet" href="../css/topbar.css">
</head>

<body>
    <?php 
        session_start();
        include '../php/config.php';

        $gender = $_SESSION['admin_gender'];
        $email = $_SESSION['admin_email'];
        
        // Fetch departments associated with the admin
        $admin = "SELECT admin_id FROM ADMIN_MANAGER WHERE admin_email = '$email'";
        $result_admin = $conn->query($admin);
        if ($result_admin->num_rows > 0) {
            while ($row = $result_admin->fetch_assoc()) {
                $admin_id = $row["admin_id"];
            }
        }

        $dept = "SELECT dept_name FROM DEPARTMENT WHERE admin_id = $admin_id";
        $result_dept = $conn->query($dept);
        $department_names = array();
        if ($result_dept->num_rows > 0) {
            while ($row = $result_dept->fetch_assoc()) {
                $department_names[] = $row["dept_name"];
            }
        }
    ?>

    <div class="container">
        <?php include 'adminSidebar.php'; ?>
        <div class="main">
            <?php include 'adminTopbar.php'; ?>

            <section id="addEmployee">
                <div class="box">
                    <div class="title">
                        <p>Add Employee</p>
                    </div>

                    <form action="../php/process.php" method="post" name="registration-form" onsubmit="validateRegistrationForm()">
                        <p>
                            <label for="emp_name">Employee Name :</label>
                            <input type="text" name="emp_name" id="emp_name" required/>
                        </p>

                        <p>
                            <label for="emp_email">Employee Email :</label>
                            <input type="email" name="emp_email" id="emp_email" required />
                        </p>

                        <p>
                            <label for="emp_phone">Employee Contact Number :</label>
                            <input type="number" name="emp_phone" id="emp_phone" required/>
                        </p>

                        <p>
                            <label for="emp_gender">Employee Gender :</label>
                            <select name="emp_gender" id="emp_gender" required>
                                <option value="" disabled selected>---- Select Gender ----</option>
                                <option value="male">Male</option>
                                <option value="female">Female</option>
                                <option value="other">Other</option>
                            </select>
                        </p>

                        <p>
                            <label for="dept_name">Department Name :</label>
                            <select name="dept_name" id="dept_name" required>
                                <option value="" disabled selected>---- Select Department ----</option>
                                <?php 
                                    foreach ($department_names as $dept_name) {
                                        echo "<option>$dept_name</option>";
                                    }
                                ?>
                            </select>
                        </p>

                        <p>
                            <label for="emp_pass">Password :</label>
                            <input type="password" name="emp_pass" id="emp_pass" required/>
                        </p>

                        <p>
                            <label for="emp_c_pass">Confirm password :</label>
                            <input type="password" name="emp_c_pass" id="emp_c_pass" required/>
                        </p>

                        <div class="submitBtn">
                            <button type="submit" name="addEmployee">Add</button>
                        </div>
                    </form>
                </div>
            </section>
        </div>
    </div>

    <script src="../js/adminDashboard.js"></script>    
    <script src="../js/validation.js"></script>
</body>
</html>
```

---

## **Admin Dashboard**

The dashboard page provides an overview of key metrics like the total number of departments, employees, tasks, and completed tasks. It helps the admin monitor the overall progress and performance of the organization.

**Description:**
- The admin dashboard displays key statistics such as total departments, total employees, total tasks, and completed tasks.
- The data is fetched dynamically from the database and displayed in a simple and user-friendly layout.

### Code:

```php
<!DOCTYPE html>
<html lang="en">

<head>
    <?php
        $pageTitle = "Dashboard"; 
        $cssFileName = "../css/admin.css";
        include "../head.php"; 
    ?> 


    <link rel="stylesheet" href="../css/sidebar.css">
    <link rel="stylesheet" href="../css/topbar.css">
</head>

<body>
    <?php 
        session_start();
        include '../php/config.php';
        
        // Fetch total departments, employees, and tasks
        $totalDeptQuery = "SELECT COUNT(*) as total_dept FROM DEPARTMENT";
        $totalEmpQuery = "SELECT COUNT(*) as total_emp FROM EMPLOYEE";
        $totalTaskQuery = "SELECT COUNT(*) as total_task FROM TASK";
        $completedTaskQuery = "SELECT COUNT(*) as completed_task FROM TASK WHERE task_status = 'completed'";

        $totalDeptResult = $conn->query($totalDeptQuery);
        $totalEmpResult = $conn->query($totalEmpQuery);
        $totalTaskResult = $conn->query($totalTaskQuery);
        $completedTaskResult = $conn->query($completedTaskQuery);
        
        $total_dept = $totalDeptResult->fetch_assoc()['total_dept'];
        $total_emp = $totalEmpResult->fetch_assoc()['total_emp'];
        $total_task = $totalTaskResult->fetch_assoc()['total_task'];
        $completed_task = $completedTaskResult->fetch_assoc()['completed_task'];
    ?>

    <div class="container">
        <?php include 'adminSidebar.php'; ?>
        <div class="main">
            <?php include 'adminTopbar.php'; ?>

            <section id="dashboard">
                <div class="box">
                    <div class="title">
                        <p>Dashboard</p>
                    </div>
                    <div class="dashboard-info">
                        <div class="card">
                            <h3>Total Departments</h3>
                            <p><?php echo $total_dept; ?></p>
                        </div>
                        <div class="card">
                            <h3>Total Employees</h3>
                            <p><?php echo $total_emp; ?></p>
                        </div>
                        <div class="card">
                            <h3>Total Tasks</h3>
                            <p><?php echo $total_task; ?></p>
                        </div>
                        <div class="card">
                            <h3>Completed Tasks</h3>
                            <p><?php echo $completed_task; ?></p>
                        </div>
                    </div>
                </div>
            </section>
        </div>
    </div>

    <script src="../js/adminDashboard.js"></script>    
</body>
</html>
```

---

## **Employee Payment Management**

This page allows the admin to manage employee payments by entering the employee ID and the amount to be paid.

**Description:**
- The form accepts the employee ID and payment amount and submits the data for processing.
- This is typically used for processing salary payments or bonuses for employees.

### Code:

```php
<!DOCTYPE html>
<html lang="en">

<head>
    <?php
        $pageTitle = "Employee Payment"; 
        $cssFileName = "../css/admin.css";
        include "../head.php"; 
    ?> 
    <link rel="stylesheet" href="../css/sidebar.css">
    <link rel="stylesheet" href="../css/topbar.css">
</head>

<body>
    <?php 
        session_start();
        include "../php/config.php";
        $gender = $_SESSION['admin_gender'];
        $name = $_SESSION['admin_name'];
    ?>

    <div class="container">
        <?php include 'adminSidebar.php'; ?>
        <div class="main">
            <?php include 'adminTopbar.php'; ?>

            <section id="employeePayment">
                <div class="box">
                    <div class="title">
                        <p>Employee Payment</p>
                    </div>

                    <form action="../php/process.php" method="post" name="payment-form">
                        <p>
                            <label for="emp_id">Employee ID :</label>
                            <input type="number" name="emp_id" id="emp_id" required />
                        </p>

                        <p>
                            <label for="payment_amount">Amount :</label>
                            <input type="number" name="payment_amount" id="payment_amount" required />
                        </p>

                        <div class="submitBtn">
                            <button type="submit" name="payEmployee">Pay</button>
                        </div>
                    </form>
                </div>
            </section>
        </div>
    </div>

    <script src="../js/adminDashboard.js"></script>    
</body>
</html>
```

---

This detailed explanation will help developers and collaborators easily understand the functionalities of each page and modify the code as needed. Let me know if you need further assistance!