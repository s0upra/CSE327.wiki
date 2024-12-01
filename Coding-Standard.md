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
# HTML Coding Guidelines

## Table of Contents
1. [Document Structure](#document-structure)
2. [Semantic HTML](#semantic-html)
3. [Attributes and Naming](#attributes-and-naming)
4. [Forms](#forms)
5. [PHP Integration](#php-integration)
6. [Accessibility](#accessibility)
7. [Performance and Best Practices](#performance-and-best-practices)
8. [File Organization](#file-organization)

## Document Structure

### Basic HTML5 Template
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Page Title</title>
    <link rel="stylesheet" href="path/to/stylesheet.css">
</head>
<body>
    <!-- Page content -->
    <script src="path/to/script.js"></script>
</body>
</html>
```

### Key Requirements
- Always use HTML5 doctype
- Specify language attribute
- Include viewport meta tag for responsiveness
- Use UTF-8 character encoding

## Semantic HTML

### Structure Elements
- Use semantic tags for better structure:
  - `<header>`
  - `<nav>`
  - `<main>`
  - `<section>`
  - `<article>`
  - `<footer>`

### Example of Semantic Structure
```html
<body>
    <header>
        <nav>
            <!-- Navigation content -->
        </nav>
    </header>
    
    <main>
        <section id="hero">
            <!-- Hero section content -->
        </section>
        
        <section id="features">
            <!-- Features content -->
        </section>
    </main>
    
    <footer>
        <!-- Footer content -->
    </footer>
</body>
```

## Attributes and Naming

### Class and ID Naming
- Use lowercase
- Use descriptive names
- Use kebab-case for classes
- Use meaningful, semantic names

```html
<div class="feature-box">
    <section id="about-section">
        <!-- Content -->
    </section>
</div>
```

### Attribute Best Practices
- Always quote attribute values
- Use boolean attributes without value
- Keep attributes lowercase

```html
<input type="text" required disabled>
<button class="submit-btn" aria-label="Submit Form">
```

## Forms

### Form Structure
- Always include `method` and `action`
- Use `label` elements
- Add `required` attributes
- Include meaningful `name` attributes

```html
<form action="/php/process.php" method="post">
    <label for="name">Name:</label>
    <input type="text" id="name" name="name" required>
    
    <label for="email">Email:</label>
    <input type="email" id="email" name="email" required>
    
    <button type="submit">Submit</button>
</form>
```

## PHP Integration

### Embedding PHP
- Use PHP for dynamic content generation
- Separate logic from presentation
- Use include files for repeated sections

```php
<!DOCTYPE html>
<html lang="en">
<head>
    <?php
        $pageTitle = "Page Title";
        $cssFileName = "path/to/style.css";
        include "head.php";
    ?>
</head>
<body>
    <?php include "header.php"; ?>
    
    <main>
        <?php 
            // Dynamic content generation
            foreach ($items as $item) {
                echo "<div class='item'>{$item['name']}</div>";
            }
        ?>
    </main>
</body>
</html>
```

## Accessibility

### Accessibility Guidelines
- Use meaningful `alt` text for images
- Provide `aria-label` for interactive elements
- Ensure keyboard navigation
- Use appropriate heading hierarchy

```html
<img src="logo.png" alt="Company Logo" aria-label="Home">
<button aria-label="Close menu">×</button>
```

## Performance and Best Practices

### CSS and JavaScript
- Place CSS in `<head>`
- Place scripts at end of `<body>`
- Use async/defer for non-critical scripts

```html
<head>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <!-- Content -->
    <script src="script.js" defer></script>
</body>
```

### External Resources
- Minimize external libraries
- Use CDN with integrity checks
- Optimize font and icon loading

```html
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
```

## File Organization

### Folder Structure
```
project/
│
├── index.php
├── css/
│   ├── index.css
│   └── admin.css
│
├── js/
│   ├── index.js
│   └── adminDashboard.js
│
├── images/
│   ├── logo.png
│   └── background.png
│
└── php/
    ├── config.php
    └── process.php
```

### Naming Conventions
- Use lowercase
- Use descriptive names
- Separate concerns into different files

## Additional Recommendations

- Validate HTML using W3C validator
- Test responsiveness across devices
- Use browser developer tools for debugging
- Keep code clean and well-commented
- Follow consistent indentation

## Continuous Improvement
- Stay updated with HTML5 standards
- Learn and implement web accessibility
- Optimize for performance
- Conduct regular code reviews
# SQL Coding Guidelines

## 1. Naming Conventions

### 1.1 Database and Table Names
- Use uppercase for database and table names
- Use descriptive, singular names
- Use snake_case for multi-word names
- Avoid abbreviations where possible

**Good Examples:**
- `EMPLOYEE_TASK_MANAGEMENT`
- `ADMIN_MANAGER`
- `TASK_STATUS`

**Bad Examples:**
- `employeetaskmanagement`
- `adminmgr`
- `taskstat`

### 1.2 Column Names
- Use lowercase for column names
- Use descriptive names
- Use snake_case for multi-word names
- Include the table name or a prefix for clarity

**Good Examples:**
- `admin_name`
- `emp_email`
- `task_priority`

**Bad Examples:**
- `name`
- `email`
- `priority`

## 2. Table Design

### 2.1 Primary Keys
- Always use an auto-incrementing integer primary key
- Name the primary key `{table_name}_id`
- Mark as `NOT NULL`

**Example:**
```sql
CREATE TABLE EMPLOYEE (
    emp_id INT NOT NULL AUTO_INCREMENT PRIMARY KEY,
    ...
);
```

### 2.2 Foreign Keys
- Always reference a primary key in another table
- Use `ON DELETE` strategies thoughtfully
  - `SET NULL` for optional relationships
  - `CASCADE` for dependent relationships
- Include indexes for foreign key columns

**Example:**
```sql
FOREIGN KEY (dept_id) REFERENCES DEPARTMENT(dept_id) ON DELETE SET NULL
```

## 3. Data Types

### 3.1 String Columns
- Use appropriate length limits
- Use `VARCHAR` for variable-length strings
- Choose the smallest type that fits your data
- Always specify `NOT NULL` where appropriate

**Examples:**
- Short names: `VARCHAR(30)`
- Emails: `VARCHAR(50)`
- Descriptions: `VARCHAR(255)`

### 3.2 Timestamp Columns
- Use `TIMESTAMP` for date and time tracking
- Utilize default and auto-update features
- Consider timezone implications

**Example:**
```sql
startDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
```

## 4. Security Practices

### 4.1 Passwords
- Always hash passwords
- Use strong hashing algorithms (e.g., bcrypt)
- Use `VARCHAR(255)` to accommodate hash lengths
- Never store plain-text passwords

**Example:**
```sql
admin_pass VARCHAR(255) NOT NULL
```

### 4.2 Unique Constraints
- Use `UNIQUE` for columns that should not have duplicates
- Apply to emails, usernames, etc.

**Example:**
```sql
admin_email VARCHAR(30) UNIQUE NOT NULL
```

## 5. Normalization

### 5.1 Relationship Design
- Separate concerns into different tables
- Create junction tables for many-to-many relationships
- Avoid redundant data storage

### 5.2 Default Values
- Use sensible default values
- Provide defaults for status tracking

**Example:**
```sql
task_status VARCHAR(20) DEFAULT 'Not Started'
task_percentage INT DEFAULT 0
```

## 6. Documentation

### 6.1 Comments
- Use comments to explain complex queries or table designs
- Describe the purpose of tables and important columns

**Example:**
```sql
-- Create table for employee task management system
CREATE TABLE TASK ( ... );
```

## 7. Version Control

### 7.1 SQL Scripts
- Separate DDL (CREATE TABLE) from DML (INSERT)
- Use incremental migration scripts
- Include database version in comments

## 8. Performance Considerations

### 8.1 Indexing
- Add indexes on frequently queried columns
- Be mindful of over-indexing
- Consider composite indexes for complex queries

**Example:**
```sql
CREATE INDEX idx_emp_dept ON EMPLOYEE(dept_id);
```

## 9. Error Handling

### 9.1 Constraint Design
- Use appropriate `ON DELETE` and `ON UPDATE` strategies
- Prevent orphaned records
- Handle potential cascading effects

## 10. Best Practices

- Always use `NOT NULL` where a column must have a value
- Prefer `UNSIGNED` for positive-only numeric types
- Keep database schema clean and normalized
- Regularly review and optimize database design
# CSS Coding Guidelines

## File Organization
- Separate CSS files for different components/sections of the website
- Keep related styles together in logical sections
- Use comments to divide and describe sections clearly

## Variable Management
- Use CSS custom properties (`:root`) for consistent color schemes
- Define color palette variables at the top of the document
- Use descriptive variable names

```css
:root {
    --dark-blue: #1687a7;
    --light-blue: #e3f6f5;
    --blue: #104655;
}
```

## Naming Conventions
- Use lowercase with hyphens for class and ID names
- Be descriptive but concise
- Follow a consistent naming pattern
  - Examples: `main-container`, `sidebar-navigation`, `user-profile`

## Selector Best Practices
- Avoid overly specific selectors
- Prefer class selectors over ID selectors
- Use meaningful, semantic class names
- Minimize nesting to improve performance

## Responsive Design
- Use media queries for different screen sizes
- Define breakpoints consistently
- Create mobile-first or desktop-first approach based on project needs

```css
@media only screen and (max-width: 800px) {
    /* Tablet styles */
}

@media only screen and (max-width: 500px) {
    /* Mobile styles */
}
```

## Comments and Organization
- Use clear, descriptive comments to separate sections
- Comment complex or non-obvious style rules
- Maintain a logical flow in your stylesheet

```css
/* ---- Header Section ---- */
.navbar { ... }

/* ---- Navigation Links ---- */
.nav-links { ... }
```

## Color and Theming
- Use variable-based color system
- Maintain consistent color palette
- Consider accessibility in color choices

## Performance Considerations
- Minimize use of expensive CSS properties
- Avoid unnecessary specificity
- Use shorthand properties when possible

## Flexbox and Grid
- Prefer modern layout techniques like Flexbox and Grid
- Use consistent approach to layout across the project

## Pseudo-classes and Interactions
- Style `:hover`, `:focus`, and `:active` states
- Provide visual feedback for user interactions

```css
.button:hover {
    background-color: var(--dark-blue);
    color: var(--light-blue);
}
```

## Typography
- Use consistent font families
- Define font sizes using relative units (rem, em)
- Maintain readability across different screen sizes

## Best Practices Checklist
- [ ] Use CSS variables for consistent theming
- [ ] Separate concerns into different CSS files
- [ ] Use meaningful class names
- [ ] Implement responsive design
- [ ] Add comments for complex styles
- [ ] Optimize for performance
- [ ] Ensure cross-browser compatibility

## Example Project Structure
```
styles/
│
├── base.css          # Global styles and variables
├── layout.css        # Overall page layout
├── components/
│   ├── navigation.css
│   ├── buttons.css
│   └── forms.css
│
└── responsive.css    # Media queries
```
# Java Coding Guidelines

## General Principles
1. **Consistency**: Maintain a uniform coding style throughout the project
2. **Readability**: Write clear, understandable code
3. **Performance**: Write efficient and optimized code
4. **Security**: Implement robust error handling and input validation

## Naming Conventions
### Classes
- Use PascalCase
- Descriptive and meaningful names
- Nouns that describe the class's purpose
- Examples:
  ```java
  public class EmployeeManager
  public class UserAuthentication
  ```

### Methods
- Use camelCase
- Verb or verb phrases describing the action
- Start with a verb
- Examples:
  ```java
  public void calculateSalary()
  public boolean validateUserInput()
  private String formatEmployeeName()
  ```

### Variables
- Use camelCase
- Short but descriptive names
- Avoid single-letter variables except in loops
- Examples:
  ```java
  int employeeCount;
  String userEmail;
  ```

### Constants
- Use UPPER_SNAKE_CASE
- All uppercase with underscores
- Examples:
  ```java
  public static final int MAX_EMPLOYEES = 100;
  private static final String DATABASE_URL = "jdbc:mysql://localhost:3306/company";
  ```

## Code Structure and Organization
### Package Naming
- Use reverse domain name convention
- All lowercase
- Example:
  ```java
  com.companyname.projectname.modulename
  ```

### Class Design
- Keep classes focused and with a single responsibility
- Use interfaces and abstract classes effectively
- Prefer composition over inheritance
- Make classes and methods final when not intended for inheritance

### Method Design
- Methods should do one thing and do it well
- Keep methods short (preferably under 20 lines)
- Use meaningful parameter names
- Return early to reduce nesting

## Error Handling
### Exception Handling
- Use specific exceptions
- Never catch `Exception` broadly
- Always log exceptions
- Use try-with-resources for automatic resource management

```java
try (Connection conn = DriverManager.getConnection(URL)) {
    // Database operations
} catch (SQLException e) {
    logger.error("Database connection error", e);
    throw new DatabaseException("Could not connect to database", e);
}
```

## Input Validation
- Validate all inputs
- Use regular expressions for complex validations
- Throw meaningful exceptions for invalid inputs

```java
public void registerUser(String email, String password) {
    if (!isValidEmail(email)) {
        throw new InvalidInputException("Invalid email format");
    }
    if (!isStrongPassword(password)) {
        throw new InvalidInputException("Weak password");
    }
}
```

## Performance Best Practices
- Use appropriate data structures
- Minimize object creation
- Use `StringBuilder` for string concatenation
- Prefer `ArrayList` over `LinkedList` for most use cases
- Use `final` for values that won't change

## Annotations and Documentation
### JavaDoc
- Document public and protected methods
- Describe parameters, return values, and exceptions
- Keep documentation concise and clear

```java
/**
 * Registers a new employee in the system.
 * 
 * @param employee The employee to register
 * @return Employee ID of the registered employee
 * @throws RegistrationException if registration fails
 */
public int registerEmployee(Employee employee) throws RegistrationException {
    // Implementation
}
```

## Security Considerations
- Never store sensitive information in plain text
- Use prepared statements for database queries
- Implement proper authentication and authorization
- Sanitize and validate all external inputs
- Use `java.security` package for cryptographic operations

## Logging
- Use a logging framework like SLF4J or Log4j
- Log errors, warnings, and important events
- Never log sensitive information
- Use appropriate log levels

```java
private static final Logger logger = LoggerFactory.getLogger(UserService.class);

public void processUser(User user) {
    try {
        logger.info("Processing user: {}", user.getUsername());
        // Process logic
    } catch (Exception e) {
        logger.error("Error processing user", e);
    }
}
```

## Version Control Best Practices
- Use meaningful commit messages
- Create feature branches
- Use pull requests for code reviews
- Keep commits small and focused

## Recommended Tools
- IDE: IntelliJ IDEA or Eclipse
- Build Tool: Maven or Gradle
- Static Code Analysis: SonarQube
- Testing: JUnit, Mockito
- Code Coverage: JaCoCo

## Continuous Improvement
- Regularly review and refactor code
- Stay updated with Java best practices
- Conduct code reviews
- Encourage team knowledge sharing
