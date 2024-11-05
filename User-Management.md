# User Management

## Overview

The User Management system provides comprehensive functionality for managing users in the VPN management panel. This includes user creation, modification, listing, and deletion with features like balance tracking, referral system, and Telegram integration.

## Table of Contents
* [User Properties](#user-properties)
* [Managing Users](#managing-users)
* [Searching and Filtering](#searching-and-filtering)
* [User Actions](#user-actions)
* [Technical Details](#technical-details)

## User Properties

### Basic Information
* **Username**: 3-32 characters, alphanumeric with underscores (e.g., `john_doe`)
* **First Name**: User's first name
* **Last Name**: User's last name (optional)
* **Password**: Required for account creation

### Contact Information
* **Telegram Chat ID**: Unique identifier for Telegram integration
* **Telegram Username**: User's Telegram handle
* **Phone Number**: Contact phone number
* **Email Address**: User's email address

### System Properties
* **Balance**: User's current balance (displayed in readable format)
* **Enable**: Toggle user account activation
* **Banned**: User ban status
* **Force Join Channel**: Require channel membership
* **Created At**: Account creation timestamp
* **Modified At**: Last modification timestamp

## Managing Users

### Creating a New User

1. Click the purple **CREATE** button
2. Fill in the required fields:
   * First Name
   * Last Name (optional)
   * Username
   * Password
   * Telegram Chat ID
   * Telegram Username
   * Phone Number

3. Configure additional settings:
   * Enable: Toggle account activation
   * Banned: Set ban status
   * Force Join Channel: Require channel membership

4. Click **SUBMIT** to create the user

### User List View

The main user interface displays:
* ID
* Full Name
* Balance
* Type (Unique identifiers)
* Enable Status
* Modified Date
* Action buttons

## Searching and Filtering

### Search Options
* Use the search bar to filter by:
  * First Name
  * Last Name
  * Username
  * Telegram Username
  * Telegram Chat ID

### Sorting
Click the "Created" dropdown to sort by:
* Creation date (ascending/descending)
* Modified date
* First name
* Last name
* Telegram username

### Additional Filters
* **Is debt**: Show users with negative balance
* **Enable/Disable**: Filter by account status

## User Actions

Each user entry has the following action buttons:

### View/Edit Actions
* 🗑️ **Delete**: Remove user account
* ✏️ **Edit**: Modify user information
* 👥 **Accounts**: Manage user's accounts
* 👤 **Profile**: View user profile
* 💬 **Message**: Send message to user

### Edit Options
When editing a user, you can modify:
* Basic information
* Contact details
* Account status
* System settings

## Technical Details

### Username Requirements
* 3-32 characters length
* Allowed characters: a-z, 0-9, underscore
* Underscores cannot be at start/end
* Must be unique in system

### API Endpoints

#### Create User
```http
POST /users/
```

#### Modify User
```http
PUT /users/{user_id}
```

#### Get User
```http
GET /users/{user_id}
```

#### Delete User
```http
DELETE /users/{user_id}
```

#### List Users
```http
GET /users/
```

Query Parameters:
* `offset`: Pagination offset
* `limit`: Results per page
* `sort`: Sorting options
* `enable`: Filter by status
* `is_debt`: Show users with debt
* `q`: Search query

### Database Schema

Key fields in the User model:
```sql
id: Integer (Primary Key)
username: String(128)
first_name: String(128)
last_name: String(128)
telegram_chat_id: BigInteger
telegram_username: String(128)
phone_number: String(128)
email_address: String(128)
balance: BigInteger
enable: Boolean
banned: Boolean
force_join_channel: Boolean
created_at: DateTime
modified_at: DateTime
```

### Related Features
* Account Management
* Order History
* Payment Processing
* Transaction Records
* Notifications System
* Club Scoring System
* Referral System

## Best Practices

### User Creation
1. Validate all input fields
2. Check for username uniqueness
3. Verify Telegram information
4. Set appropriate initial balance
5. Configure default settings

### User Management
1. Regular account status review
2. Monitor user balances
3. Check for suspicious activities
4. Maintain user privacy
5. Regular data backup

### Security Considerations
1. Password hashing using bcrypt
2. Input validation and sanitization
3. Rate limiting on API endpoints
4. Access control checks
5. Audit logging

---

## Common Issues and Solutions

### Username Issues
* **Problem**: Invalid username format
* **Solution**: Ensure username follows the pattern: ^(?=\w{3,32}\b)[a-zA-Z0-9]+(?:_[a-zA-Z0-9]+)*$

### Balance Management
* **Problem**: Incorrect balance display
* **Solution**: Use `balance_readable` property for formatted display

### Telegram Integration
* **Problem**: Duplicate Telegram username
* **Solution**: Verify uniqueness before assignment

## Support and Maintenance

### Regular Tasks
- [ ] User database backup
- [ ] Balance reconciliation
- [ ] Account status review
- [ ] Security audit
- [ ] Performance monitoring

### Contact Support
For additional assistance:
* Create support ticket
* Contact system administrator
* Check system logs

---

_Last updated: [Current Date]_

**Note:** Keep this documentation updated with system changes.