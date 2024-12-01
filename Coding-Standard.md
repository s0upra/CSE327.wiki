# Introduction: 
Coding standards help ensure that code is consistent, readable, and maintainable across a project. We will follow the PHP coding standards so that we all are able to understand the code while we will doing individually. A coding standard serves as a guideline for the entire team to follow in order to understand the code. 

# Naming Conventions: 
### 1.	Variable name: 
Use the camelCase for the variable and function names. 
Example: ‘$myVariable’, ‘calculateValue()’

### 2.	Class name:
Use PascalCase for class names. 
Example: ‘MyClass’

### 3.	Constants Name:
Use UPPER_CASE for constants
Example: ‘MAX_LIMIL’

### 4.	File Name: 
Lower cases letter should be used to name files in a descriptive manner. Words should be separated by hyphens. 
Example: ‘index.php’, ‘admin-dashboard’, ‘student-dashboard’.

### 5.	Spacing: 
Place a space between operators (=).
Example: $variable = “something”.

### 6.	Comments and Documentation: 
Use phpDocumentor to document classes, methods, and properties. 
Explain the purpose and functionality of the code, not just what it does.
Use single-line comments (‘//’) sparingly and only for clarifications. 

### 7.	Function and methods:
Keep functions and methods short and focused. 
Use descriptive names that explain their purpose. 

### 8.	Coding Standards Tools: 
Utilize tools like PHP Code Sniffer (VS Code Extension) to automatically enforce coding standards. 


# PHP Coding Guidelines

## Table of Contents
1. [File Organization](#file-organization)
2. [Naming Conventions](#naming-conventions)
3. [Security Practices](#security-practices)
4. [Database Interactions](#database-interactions)
5. [Session Management](#session-management)
6. [Error Handling](#error-handling)
7. [Code Structure](#code-structure)
8. [Authentication](#authentication)

## File Organization

### PHP File Structure
- Use clear and descriptive file names
- Separate concerns into different files:
  - `config.php`: Database connection
  - `process.php`: Form processing and server-side logic
  - Page-specific PHP files for different views/sections

### File Naming Conventions
- Use lowercase with underscores for file names
- Be descriptive: `admin_login.php`, `employee_dashboard.php`
- Keep file names related to their primary function

## Naming Conventions

### Variables
- Use lowercase with underscores
- Be descriptive and meaningful
  - Good: `$employee_name`, `$task_priority`
  - Avoid: `$x`, `$temp`

### Functions
- Use camelCase for function names
- Start with a verb describing the action
  - `addEmployee()`, `updateTaskStatus()`

### Database Tables
- Use UPPERCASE for table names
- Use singular nouns
- Examples: `EMPLOYEE`, `DEPARTMENT`, `TASK`

### Database Columns
- Use lowercase with underscores
- Prefix with table name or use clear naming
  - `emp_name`, `dept_id`, `task_priority`

## Security Practices

### Password Handling
- Always use `password_hash()` for storing passwords
- Use `password_verify()` for password verification
- Use `PASSWORD_BCRYPT` algorithm
```php
$hashed_password = password_hash($password, PASSWORD_BCRYPT);
```

### Input Validation
- Always validate and sanitize user inputs
- Use prepared statements to prevent SQL injection
```php
$stmt = $conn->prepare("SELECT * FROM EMPLOYEE WHERE emp_email = ?");
$stmt->bind_param('s', $email);
```

### Session Security
- Use `session_regenerate_id()` after login to prevent session fixation
- Destroy sessions on logout
- Set appropriate session timeout

## Database Interactions

### Connection
- Use a centralized `config.php` for database connection
- Handle connection errors gracefully
```php
if ($conn->connect_error) {
    die("Connection failed: " . $conn->connect_error);
}
```

### Prepared Statements
- Always use prepared statements for database queries
- Bind parameters to prevent SQL injection
- Close statements after use

### Error Handling
- Log database errors
- Provide generic error messages to users
- Never expose detailed error information in production

## Session Management

### Session Initialization
- Start session at the beginning of pages requiring authentication
```php
session_start();
```

### Authentication Checks
- Implement session checks on protected pages
```php
if (!isset($_SESSION['employee_loggedin']) || $_SESSION['employee_loggedin'] !== TRUE) {
    header("Location: login.php");
    exit();
}
```

## Error Handling

### User Feedback
- Use JavaScript alerts for user notifications
- Provide clear, actionable error messages
```php
echo "<script>alert('Employee Added Successfully');</script>";
```

### Redirection
- Always redirect after form submissions
- Use appropriate HTTP response codes

## Code Structure

### Separation of Concerns
- Keep HTML and PHP separate
- Use include files for repeated sections
- Create modular, reusable code

### Comments
- Add comments for complex logic
- Explain the purpose of functions and complex operations
- Keep comments concise and meaningful

## Authentication

### Admin vs Employee
- Implement role-based access control
- Store user roles in session variables
- Check role before allowing access to specific pages

### Logout Mechanism
- Provide a clear logout function
- Destroy all session data
```php
session_destroy();
header("Location: index.php");
```

## Best Practices

- Follow PHP-FIG PSR standards
- Use type hinting when possible
- Keep functions small and focused
- Avoid global variables
- Use constants for repeated values

## Recommended Tools
- PHP_CodeSniffer for code quality
- PHPStan for static analysis
- Composer for dependency management

## Continuous Improvement
- Regularly review and update security practices
- Stay informed about PHP best practices
- Conduct code reviews
