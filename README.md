# VoltTrack2 - Multi-Role Electricity Billing System

A complete electricity billing management system with role-based access control for Consumers, Staff, and Administrators.

## 🚀 Features

### Multi-Role Authentication System
- **User/Consumer Portal**: View bills, readings, meter info, and tariffs
- **Staff Portal**: Add meter readings and manage customer data
- **Admin Portal**: Manage staff, create invoices, view system statistics

### Security Features
- Bcrypt password hashing
- Session-based authentication using sessionStorage
- Role-based authorization middleware
- Automatic session expiry on browser close
- Protected API endpoints with HTTP_X_SESSION header

### Consumer Portal (5 Pages)
1. **Dashboard** - Stats cards, consumption trends, recent bills with Chart.js visualizations
2. **Bills** - Complete billing history with filtering and payment functionality
3. **Readings** - Meter reading history with summary statistics
4. **Meter Info** - Meter details and consumption chart
5. **Tariffs** - Progressive tariff slabs with bill calculator

### Staff Portal (2 Pages)
1. **Meter Readings** - Add new meter readings with validation
2. **Customers** - Search customers, view details in modal

### Admin Portal (4 Pages)
1. **Dashboard** - System statistics with charts (consumers, revenue, staff, pending payments)
2. **Staff Management** - Create staff accounts, view list, deactivate staff
3. **Invoice Management** - Create invoices with consumer selection, reading selection, and tariff preview
4. **Consumer Management** - View all consumers with filtering, billing status, and detail modal

## 📋 Prerequisites

- PHP 7.4 or higher
- MySQL 5.7 or higher
- Web server (Apache/Nginx)
- Modern web browser with JavaScript enabled

## 🛠️ XAMPP Deployment Guide

### Step 1: Install XAMPP

1. Download XAMPP from [https://www.apachefriends.org](https://www.apachefriends.org)
2. Install XAMPP (default location: `C:\xampp` on Windows)
3. Launch XAMPP Control Panel

### Step 2: Start Services

1. Open XAMPP Control Panel
2. Start **Apache** (web server)
3. Start **MySQL** (database server)
4. Verify both services show green "Running" status

### Step 3: Deploy Application Files

1. Copy the entire `volttrack2` folder to XAMPP's web directory:
   ```
   C:\xampp\htdocs\volttrack2
   ```
2. Your folder structure should look like:
   ```
   C:\xampp\htdocs\volttrack2\
   ├── api/
   ├── consumer/
   ├── staff/
   ├── admin/
   ├── css/
   ├── js/
   ├── components/
   └── index.html
   ```

### Step 4: Create Database

1. Open your browser and go to: `http://localhost/phpmyadmin`
2. Click on "New" in the left sidebar
3. Enter database name: `volttrack2`
4. Select collation: `utf8mb4_general_ci`
5. Click "Create"

### Step 5: Configure Database Connection

The application is pre-configured for XAMPP with these default settings in `api/config.php`:

```php
define('DB_HOST', 'localhost');
define('DB_PORT', 3306);
define('DB_USER', 'root');
define('DB_PASS', ''); // Default XAMPP has no password
define('DB_NAME', 'volttrack2');
```

**Note**: If you've set a MySQL root password, update `DB_PASS` in `volttrack2/api/config.php`

### Step 6: Initialize Database

1. Open your browser and navigate to:
   ```
   http://localhost/volttrack2/api/setup.php
   ```
2. You should see a success message with test phone numbers
3. This automatically:
   - Creates all database tables
   - Sets up the admin account
   - Seeds 15 test consumers with 6 months of billing data

### Step 7: Access the Application

Navigate to:
```
http://localhost/volttrack2/
```

The system will redirect you to the login page automatically.

### Step 8: Test the System

#### Test Admin Access
- **Phone**: `9999999999`
- **Password**: `Admin@123`
- Access admin dashboard to create staff accounts

#### Test Consumer Access
Use any of these test phone numbers with password: `VoltTrack2024`
- 9847100001, 9446200002, 9995300003, 8547400004, 7034500005
- 8281600006, 9961700007, 9562800008, 7025900009, 8943000010
- 9847111111, 9446222222, 9995333333, 8547444444, 7034555555

#### Test Consumer Signup
1. Click "Sign Up" tab on auth page
2. Fill in consumer details (name, address, phone, meter_id, password)
3. Use meter_id from 1-15 (created during setup)
4. System will auto-login after successful signup

#### Test Staff Account Creation
1. Login as admin
2. Go to "Staff Management" page
3. Create a new staff account with name, phone, and password
4. Logout and login with staff credentials
5. Verify staff portal access

## 🔧 XAMPP Troubleshooting

### Apache Won't Start
- **Port 80 conflict**: Another application (Skype, IIS) may be using port 80
- **Solution**: Stop the conflicting service or change Apache port in XAMPP config

### MySQL Won't Start
- **Port 3306 conflict**: Another MySQL instance may be running
- **Solution**: Stop other MySQL services or change port in XAMPP config

### Database Connection Failed
- Verify MySQL is running in XAMPP Control Panel
- Check database name is exactly `volttrack2`
- Verify `api/config.php` has correct credentials
- Default XAMPP MySQL user is `root` with empty password

### 404 Not Found
- Ensure files are in `C:\xampp\htdocs\volttrack2\`
- Access via `http://localhost/volttrack2/` (not `http://localhost/`)
- Check Apache is running

### Blank Page or PHP Errors
- Check Apache error logs: `C:\xampp\apache\logs\error.log`
- Verify PHP is enabled in XAMPP
- Ensure all PHP files have proper opening `<?php` tags

### Setup.php Shows Errors
- Verify database `volttrack2` exists in phpMyAdmin
- Check MySQL user has CREATE, INSERT, SELECT permissions
- Clear browser cache and retry

## 🔐 Default Credentials

### Admin Account
- **Phone**: 9999999999
- **Password**: Admin@123

### Test Consumer Accounts
All test consumers have the temporary password: **VoltTrack2024**

Test phone numbers:
- 9847100001
- 9446200002
- 9995300003
- 8547400004
- 7034500005
- 8281600006
- 9961700007
- 9562800008
- 7025900009
- 8943000010
- 9847111111
- 9446222222
- 9995333333
- 8547444444
- 7034555555

## 📁 Project Structure

```
volttrack2/
├── index.html                 # Entry point (redirects to auth.php)
├── auth.php                   # Login/Signup page
├── README.md                  # This file
│
├── api/                       # Backend API endpoints
│   ├── config.php            # Database configuration
│   ├── helpers.php           # Shared functions (getDB, authorize, respond)
│   ├── setup.php             # Database setup and seeding
│   ├── login.php             # Login endpoint
│   ├── signup.php            # Signup endpoint
│   ├── consumer_data.php     # Consumer data endpoint
│   ├── pay_bill.php          # Bill payment endpoint
│   │
│   ├── staff/                # Staff API endpoints
│   │   ├── customers.php     # Get customers list
│   │   ├── customer_detail.php # Get customer details
│   │   └── add_reading.php   # Add meter reading
│   │
│   └── admin/                # Admin API endpoints
│       ├── stats.php         # System statistics
│       ├── staff_list.php    # Get staff list
│       ├── create_staff.php  # Create staff account
│       ├── deactivate_staff.php # Deactivate staff
│       ├── create_invoice.php # Create invoice
│       └── consumers.php     # Get consumers with filters
│
├── consumer/                  # Consumer portal pages
│   ├── dashboard.php
│   ├── bills.php
│   ├── readings.php
│   ├── meter.php
│   └── tariffs.php
│
├── staff/                     # Staff portal pages
│   ├── readings.php
│   └── customers.php
│
├── admin/                     # Admin portal pages
│   ├── dashboard.php
│   ├── staff.php
│   ├── invoices.php
│   └── consumers.php
│
├── components/                # Reusable PHP components
│   ├── head.php              # HTML head with dynamic CSS loading
│   ├── sidebar.php           # Navigation sidebar (role-based)
│   ├── topbar.php            # Top bar with page title
│   └── footer.php            # Footer with script loading
│
├── css/                       # Modular CSS framework
│   ├── variables.css         # Design system variables
│   ├── reset.css             # CSS reset
│   ├── components.css        # Reusable components (buttons, cards, forms, tables)
│   ├── layout.css            # Layout system (sidebar, grid, utilities)
│   └── auth.css              # Authentication page styles
│
└── js/                        # Frontend JavaScript modules
    ├── session.js            # SessionManager module
    ├── auth-guard.js         # AuthGuard module (portal protection)
    ├── logout.js             # LogoutManager module
    ├── auth.js               # Authentication page logic
    ├── api.js                # Centralized API client
    │
    ├── consumer/             # Consumer portal scripts
    │   ├── dashboard.js
    │   ├── bills.js
    │   ├── readings.js
    │   ├── meter.js
    │   └── tariffs.js
    │
    ├── staff/                # Staff portal scripts
    │   ├── readings.js
    │   └── customers.js
    │
    └── admin/                # Admin portal scripts
        ├── dashboard.js
        ├── staff.js
        ├── invoices.js
        └── consumers.js
```

## 🗄️ Database Schema

### Tables

1. **meter** - Electricity meters
   - meter_id (PK)
   - installation_date
   - meter_type

2. **consumer** - Consumer information
   - consumer_id (PK)
   - name
   - address
   - phone (UNIQUE)
   - meter_id (FK → meter)

3. **user** - Authentication and authorization
   - user_id (PK)
   - phone (UNIQUE)
   - password_hash
   - role (User/Staff/Admin)
   - name
   - consumer_id (FK → consumer, NULL for Staff/Admin)
   - is_active
   - created_at

4. **meter_reading** - Meter readings
   - reading_id (PK)
   - meter_id (FK → meter)
   - reading_date
   - units_consumed

5. **tariff** - Tariff slabs
   - tariff_id (PK)
   - min_unit
   - max_unit
   - rate_per_unit

6. **bill_payment** - Bills and payments
   - bill_id (PK)
   - consumer_id (FK → consumer)
   - month
   - total_units
   - amount
   - payment_date
   - payment_status (Paid/Unpaid)

## 🔧 API Endpoints

### Authentication
- `POST /api/login.php` - User login
- `POST /api/signup.php` - Consumer registration

### Consumer APIs
- `GET /api/consumer_data.php?consumer_id={id}` - Get consumer data (stats, bills, readings, trend, tariffs)
- `POST /api/pay_bill.php` - Mark bill as paid

### Staff APIs (Requires Staff/Admin role)
- `GET /api/staff/customers.php?search={term}` - Get customers list
- `GET /api/staff/customer_detail.php?consumer_id={id}` - Get customer details with readings
- `POST /api/staff/add_reading.php` - Add meter reading

### Admin APIs (Requires Admin role)
- `GET /api/admin/stats.php` - Get system statistics
- `GET /api/admin/staff_list.php` - Get staff list
- `POST /api/admin/create_staff.php` - Create staff account
- `PATCH /api/admin/deactivate_staff.php` - Deactivate staff
- `POST /api/admin/create_invoice.php` - Create invoice with progressive tariff calculation
- `GET /api/admin/consumers.php?search={term}&status={status}` - Get consumers with filters

## 🎨 Frontend Architecture

### Session Management
- **SessionManager** (`js/session.js`) - Handles sessionStorage operations
- **AuthGuard** (`js/auth-guard.js`) - Portal authentication and role verification
- **LogoutManager** (`js/logout.js`) - Auto-attach logout functionality

### API Client
- **API** (`js/api.js`) - Centralized API client with:
  - Automatic session header injection
  - 401 redirect to login
  - Error handling
  - Methods for all endpoints

### Page Structure
Each portal page follows this pattern:
1. PHP file includes components (head, sidebar, topbar, footer)
2. JavaScript module handles:
   - Session validation
   - Data fetching via API client
   - DOM rendering
   - Event handling

## 🎯 Key Features Implementation

### Progressive Tariff Calculation
The system implements progressive tariff calculation where different unit slabs have different rates:
- 0-100 units: ₹1.50/unit
- 101-200 units: ₹2.50/unit
- 201-300 units: ₹3.50/unit
- 301-500 units: ₹5.00/unit
- 501+ units: ₹7.00/unit

Example: 250 units consumed
- First 100 units: 100 × 1.50 = ₹150
- Next 100 units: 100 × 2.50 = ₹250
- Next 50 units: 50 × 3.50 = ₹175
- **Total: ₹575**

### Role-Based Access Control
- Backend: `authorize()` function in helpers.php validates role from HTTP_X_SESSION header
- Frontend: AuthGuard.guardPortal() validates session and redirects unauthorized users
- Sidebar navigation dynamically shows role-appropriate menu items

### Session Security
- Sessions stored in browser sessionStorage (clears on browser close)
- No server-side session storage
- Session data passed via HTTP_X_SESSION header
- Backend validates session on every request

## 🧪 Testing

### Manual Testing Steps

1. **Database Setup**
   - Access `/volttrack2/api/setup.php`
   - Verify success message with test phone numbers

2. **Admin Login**
   - Login with phone: 9999999999, password: Admin@123
   - Verify redirect to admin dashboard
   - Check all 4 admin pages work

3. **Staff Creation**
   - Create a staff account from admin portal
   - Logout and login with staff credentials
   - Verify staff portal access (2 pages)

4. **Consumer Login**
   - Login with test consumer phone (e.g., 9847100001)
   - Password: VoltTrack2024
   - Verify all 5 consumer pages work

5. **Consumer Signup**
   - Logout and go to signup tab
   - Create new consumer account
   - Verify auto-login after signup

6. **Functionality Testing**
   - Consumer: Pay a bill, view charts
   - Staff: Add meter reading, search customers
   - Admin: Create invoice, deactivate staff

## 🔒 Security Considerations

### Implemented
- ✅ Password hashing with bcrypt
- ✅ SQL injection prevention (real_escape_string, prepared statements)
- ✅ Role-based authorization on all endpoints
- ✅ Session validation on every request
- ✅ XSS prevention (escapeHtml in JavaScript)
- ✅ Active status check (deactivated users cannot login)

### Production Recommendations
- Use HTTPS for all traffic
- Implement rate limiting on login endpoint
- Add CSRF token protection
- Use prepared statements for all queries
- Implement password complexity requirements
- Add account lockout after failed attempts
- Enable MySQL SSL connections
- Set secure session cookie flags
- Implement audit logging
- Add input sanitization library

## 🐛 Troubleshooting

### Database Connection Issues
- Check `api/config.php` credentials
- Verify MySQL service is running
- Check database user permissions

### 401 Unauthorized Errors
- Clear browser sessionStorage
- Re-login to get fresh session
- Check backend logs for authorization failures

### Blank Pages
- Check browser console for JavaScript errors
- Verify all CSS/JS files are loading
- Check PHP error logs

### Charts Not Displaying
- Verify Chart.js CDN is accessible
- Check browser console for errors
- Ensure data is being fetched correctly

## 📝 Development Notes

### Adding New Features
1. Backend: Create API endpoint in `api/` directory
2. Add authorization check using `authorize(['Role1', 'Role2'])`
3. Frontend: Add method to `js/api.js`
4. Create page in appropriate portal directory
5. Add navigation link in `components/sidebar.php`
6. Create JavaScript module in `js/` directory

### Code Standards
- PHP: Follow PSR-12 coding standards
- JavaScript: ES6+ with async/await
- CSS: BEM-like naming convention
- Comments: Document complex logic
- Error handling: Always use try-catch blocks

## 📄 License

This project is developed for educational purposes.

## 👥 Credits

Developed as a complete multi-role billing system with:
- Backend: PHP + MySQL
- Frontend: Vanilla JavaScript + Chart.js
- Design: Custom CSS framework
- Architecture: Modular component-based structure

---

**Version**: 2.0  
**Last Updated**: 2024  
**Status**: Production Ready ✅
