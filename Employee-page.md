---

## Index

1. [[Edit Password Page]](#edit-password-page)
2. [[Dashboard Page]](#dashboard-page)
3. [[Sidebar Navigation]](#sidebar-navigation)
4. [[Topbar Navigation]](#topbar-navigation)

---

### Edit Password Page

This page allows users to update their password. It contains a form where users can input their old password, new password, and confirm the new password.

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <?php
        $pageTitle = "Edit Password"; // Set the custom title for this page
        $cssFileName = "../css/admin.css";
        include "../head.php"; // Include the common head section
    ?> 
    <link rel="stylesheet" href="../css/sidebar.css">
    <link rel="stylesheet" href="../css/topbar.css">
</head>

<body>
    <?php 
        session_start();
        include "../php/config.php";
        $emp_id = $_SESSION['employee_id'];
        $emp = "SELECT emp_name, emp_gender FROM EMPLOYEE WHERE emp_id = $emp_id";
        $emp_result = $conn->query($emp);
        
        if ($emp_result->num_rows >= 0) {
            $emp_row = $emp_result->fetch_assoc();
            $name = $emp_row["emp_name"];
            $gender = $emp_row["emp_gender"];
        } 
    ?>
    <div class="container">
        <!-- Navigation Bar -->
        <?php include 'employeeSidebar.php' ?>
   
        <!-- Main Content -->
        <div class="main">
            <!-- Topbar -->
            <?php include 'employeeTopbar.php' ?>

            <!-- Edit Password Form -->
            <section id="editPassword">
                <div class="box">
                    <div class="title">
                        <p>Edit Password</p>
                    </div>
                    <form action="../php/process.php" method="post" name="registration-form" onsubmit="validateRegistrationForm()">
                        <p style="display: none;"><input type="text" name="emp_id" value="<?php echo $emp_id ?>" readonly required/></p>
                        <p>
                            <label for="old_password">Password :</label>
                            <input type="password" name="old_password" id="old_password" required/>
                        </p>
                        <p>
                            <label for="new_password">New Password:</label>
                            <input type="password" name="new_password" id="new_password" required/>
                        </p>
                        <p>
                            <label for="confirm_password">Confirm New Password :</label>
                            <input type="password" name="confirm_password" id="confirm_password" required/>
                        </p>
                        <div class="submitBtn">
                            <button type="submit" name="editPassword">Edit</button>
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

### Dashboard Page

The Dashboard page displays key statistics for tasks, such as new tasks, all tasks, completed tasks, and in-progress tasks.

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <?php
        $pageTitle = "Dashboard"; // Set the custom title for this page
        $cssFileName = "../css/admin.css";
        include "../head.php"; // Include the common head section
    ?> 
    <link rel="stylesheet" href="../css/sidebar.css">
    <link rel="stylesheet" href="../css/topbar.css">
</head>

<body>
    <?php 
        session_start();
        include "../php/config.php";
        $emp_id = $_SESSION['employee_id'];
        $emp = "SELECT emp_name, emp_gender FROM EMPLOYEE WHERE emp_id = $emp_id";
        $emp_result = $conn->query($emp);
        
        if ($emp_result->num_rows >= 0) {
            $emp_row = $emp_result->fetch_assoc();
            $name = $emp_row["emp_name"];
            $gender = $emp_row["emp_gender"];
        } 

        // Fetch task counts
        $newTask = "SELECT COUNT(*) as total_new_task FROM TASK_STATUS WHERE emp_id = $emp_id AND task_status = 'Not Started'";
        $newTask_result = $conn->query($newTask);
        if ($newTask_result->num_rows >= 0) {
            $newTask_row = $newTask_result->fetch_assoc();
            $total_new_task = $newTask_row["total_new_task"];
        }

        // More task queries
        $allTask = "SELECT COUNT(*) as total_task FROM TASK_STATUS WHERE emp_id = $emp_id";
        $task_result = $conn->query($allTask);
        $completedTask = "SELECT COUNT(*) as total_completed_task FROM TASK_STATUS WHERE task_status = 'Completed' AND emp_id = $emp_id";
        $completedTask_result = $conn->query($completedTask);
        $inprogressTask = "SELECT COUNT(*) as total_inprogress_task FROM TASK_STATUS WHERE task_status = 'In Progress' AND emp_id = $emp_id";
        $inprogressTask_result = $conn->query($inprogressTask);
    ?>
    <div class="container">
        <!-- Navigation Bar -->
        <?php include 'employeeSidebar.php' ?>
   
        <!-- Main Content -->
        <div class="main">
            <!-- Topbar -->
            <?php include 'employeeTopbar.php' ?>

            <!-- Dashboard Overview -->
            <section id="dashboard">
                <div class="cardBox">
                    <div class="card">
                        <div class="newTask">
                            <div class="Number"><?php echo $total_new_task ?></div>
                            <div class="CardName">New Task</div>
                        </div>
                        <div class="icon"><i class="fas fa-tasks"></i></div>
                    </div>
                    <div class="card">
                        <div class="totalTasks">
                            <div class="Number"><?php echo $total_task ?></div>
                            <div class="CardName">All Tasks</div>
                        </div>
                        <div class="icon"><i class="fas fa-tasks"></i></div>
                    </div>
                    <div class="card">
                        <div class="completedTasks">                    
                            <div class="Number"><?php echo $total_completed_task ?></div>   
                            <div class="CardName">Completed Tasks</div>
                        </div>
                        <div class="icon"><i class="fa-solid fa-file-circle-check"></i></div>
                    </div>
                    <div class="card">
                        <div class="inprogressTasks">
                            <div class="Number"><?php echo $total_inprogress_task ?></div>
                            <div class="CardName">In Progress Tasks</div>
                        </div>
                        <div class="icon"><i class="fa-solid fa-bars-progress"></i></div>
                    </div>
                </div>
            </section>             
        </div>
    </div>
    <script src="../js/adminDashboard.js"></script>
</body>
</html>
```

### Sidebar Navigation

The sidebar allows users to navigate between various pages, including the Dashboard, Task, Task Status, Edit Password, and Log Out.

```php
<?php 
    echo '<nav class="navigation">
            <ul>
                <li>
                    <a href="employeeDashboard.php">
                        <span class="icon"><img src="../images/logo-icon.png" alt="logo"></span>
                        <span class="title">Efficiency Edge</span>
                    </a>
                </li>
                <li>
                    <a href="employeeDashboard.php">
                        <span class="icon"><i class="fas fa-home"></i></span>
                        <span class="title">Dashboard</span>
                    </a>
                </li>
                <li>
                    <a href="employeeTask.php">
                    <span class="icon"><i class="fas fa-tasks"></i></span>
                    <span class="title">Task</span>
                    </a>
                </li>
                <li>
                    <a href="employeeTaskStatus.php">
                        <span class="icon"><i class="fa-solid fa-bars-progress"></i></span>
                        <span class="title">Task Status</span>
                    </a>
                </li>
                <li>
                    <a href="editPassword.php">
                        <span class="icon"><i class="fa fa-key"></i></span>
                        <span class="title">Edit Password</span>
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

### Topbar Navigation

The topbar displays the employee's profile, including their name and gender-based profile image.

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
            <!-- employee img -->
            <div class="profile">
                <div class="employee">
                    <img src="../images/'.$gender

.'.png" alt="Employee">
                </div>
                <div class="employee_name">
                    <span>'.$name.'</span>
                </div>
            </div>
        </div>';
?>
```

--- 
