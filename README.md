# Employee CRUD Application

A complete PHP-based CRUD (Create, Read, Update, Delete) application for managing employee records with status alerts and URL-based ID passing.

## Features

✅ **Create** - Add new employees with form validation
✅ **Read** - View all employees in a responsive table
✅ **Update** - Edit employee details by passing ID through URL
✅ **Delete** - Remove employees with confirmation
✅ **Status Alerts** - Visual alerts for success/error messages
✅ **Form Validation** - Server-side validation for all inputs
✅ **Duplicate Prevention** - Email uniqueness validation
✅ **Responsive Design** - Mobile-friendly interface
✅ **Auto-dismissing Alerts** - Alerts disappear after 5 seconds

## Project Structure

```
lab-5/
├── index.php          # Main dashboard - Lists all employees
├── create.php         # Form to add new employee
├── edit.php           # Form to edit employee (ID passed via URL)
├── delete.php         # Handles employee deletion
├── process.php        # Backend logic for create/update operations
├── config.php         # Database configuration
├── database.sql       # SQL script to create database and tables
└── README.md         # Documentation
```

## Setup Instructions

### 1. Create the Database

Open your MySQL client (phpMyAdmin, MySQL Command Line, etc.) and run the SQL commands from `database.sql`:

```sql
CREATE DATABASE IF NOT EXISTS employee_db;
USE employee_db;

CREATE TABLE IF NOT EXISTS employees (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    phone VARCHAR(20) NOT NULL,
    position VARCHAR(100) NOT NULL,
    salary DECIMAL(10, 2) NOT NULL,
    address TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

**Or import the database.sql file directly:**

In phpMyAdmin:
1. Go to Import tab
2. Select `database.sql` file
3. Click Import

Via Command Line:
```bash
mysql -u root -p < database.sql
```

### 2. Configure Database Connection

Edit `config.php` with your database credentials:

```php
define('DB_HOST', 'localhost');      // Your MySQL host
define('DB_USER', 'root');           // Your MySQL username
define('DB_PASS', '');               // Your MySQL password
define('DB_NAME', 'employee_db');    // Database name
```

### 3. Start the Application

1. Make sure PHP and MySQL are running
2. Place the project in your web root (`htdocs` for XAMPP, `www` for WAMP)
3. Access via browser: `http://localhost/lab-5/` or `http://localhost/lab-5/index.php`

## Usage

### View All Employees
Navigate to `index.php` - displays all employees in a table with action buttons

### Create New Employee
1. Click "+ Add New Employee" button
2. Fill in the form:
   - Full Name (required)
   - Email (required, must be unique)
   - Phone Number (required)
   - Position (required)
   - Salary (required)
   - Address (optional)
3. Click "Add Employee"
4. Success/Error alert appears on homepage

**URL after Create:** `index.php?status=created&message=Employee%20created%20successfully!`

### Update Employee
1. Click "Edit" button next to an employee
2. Employee ID is passed via URL: `edit.php?id=5`
3. Modify the form fields
4. Click "Update Employee"
5. Redirected to homepage with success/error message

**URL after Update:** `index.php?status=updated&message=Employee%20updated%20successfully!`

### Delete Employee
1. Click "Delete" button next to an employee
2. Confirm deletion in the popup
3. Employee is deleted from database
4. Redirected to homepage with success message

**URL after Delete:** `index.php?status=deleted`

### View Alert Messages

Alert appears on the homepage with different styles:

| Status | Message | Color |
|--------|---------|-------|
| success | Green background | ✓ Operation completed |
| error | Red background | ✗ Operation failed |
| created | Green background | Employee created |
| updated | Green background | Employee updated |
| deleted | Green background | Employee deleted |

**Status Codes in URL:**
- `?status=success` - Generic success
- `?status=error&message=Custom%20error%20message` - Error with custom message
- `?status=created` - Employee created
- `?status=updated` - Employee updated
- `?status=deleted` - Employee deleted

## URL Structure for ID Passing

### Edit Page (ID through URL)
```
edit.php?id=5
```
Fetches employee with ID 5 and populates the form

### Delete Process
```
delete.php?id=5
```
Deletes employee with ID 5

### Status Messages (Returned to Homepage)
```
index.php?status=success&message=Employee%20created%20successfully!
index.php?status=error&message=Email%20already%20exists
index.php?status=updated
index.php?status=deleted
```

## Form Validation

The application validates:
- ✓ All required fields are filled
- ✓ Email format is valid
- ✓ Salary is a positive number
- ✓ Email uniqueness (no duplicates)
- ✓ Employee exists before editing/deleting

## Security Features

- **SQL Injection Protection** - Uses prepared statements
- **XSS Prevention** - Uses `htmlspecialchars()` for output
- **CSRF Protection** - Can be enhanced with tokens
- **Input Sanitization** - Trims and validates all inputs
- **Database Constraints** - UNIQUE constraint on email

## Customization

### Change Alert Duration
Edit the timeout in `index.php` JavaScript:
```javascript
setTimeout(function() { ... }, 5000); // 5000 = 5 seconds
```

### Add More Fields
1. Add column to database table
2. Add input field to create.php
3. Add input field to edit.php
4. Update process.php INSERT/UPDATE queries
5. Update index.php SELECT query

### Change Colors/Styling
All CSS is inline in each file. Modify the `<style>` section:
```css
.btn-primary {
    background-color: #667eea;
}
```

## Troubleshooting

**"Connection failed" error:**
- Check MySQL is running
- Verify database credentials in `config.php`
- Ensure database exists

**"No employees found" on homepage:**
- Database table is empty (this is normal)
- Click "+ Add New Employee" to create one
- Or import sample data from `database.sql`

**Email already exists error:**
- The email is already in the database
- Use a unique email address

**Edit page shows "Employee not found":**
- Invalid ID in URL
- Employee has been deleted
- Check the URL: `edit.php?id=VALUE`

## Browser Compatibility

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## License

Free to use and modify

## Support

For issues, check:
1. MySQL connection status
2. Database table exists
3. PHP version compatibility (PHP 7.0+)
4. File permissions are correct
