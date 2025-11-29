# GazaKid MindCanvas - Backend Integration Guide

## Overview

This project now includes a fully integrated Node.js backend with Express and MongoDB for authentication and user management.

## Backend Features

1. **User Authentication**: JWT-based authentication system
2. **Default Admin Account**: Pre-seeded admin account for initial access
3. **Profile Management**: Update institution information
4. **Account Settings**: Change email and password
5. **Secure Routes**: Protected API endpoints with authentication middleware

## Default Credentials

```
Email: admin@mindcanvas.com
Password: Admin123!
```

## Backend Setup

1. Navigate to the backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. The backend is configured to use MongoDB Atlas. The connection string is already set in `.env`:
```
mongodb+srv://quitcoool_db_user:w9gnGQlILLbbw0Gk@cluster0.8d1cr5v.mongodb.net/gazakid-mindcanvas
```

4. Start the backend server:
```bash
npm run dev
```

The backend will run on `http://localhost:5000`

## API Endpoints

### Authentication

**POST** `/api/auth/login`
- Login with email and password
- Returns JWT token and user data

### User Profile

**GET** `/api/user/profile`
- Get current user profile
- Requires authentication (Bearer token)

**PUT** `/api/user/profile`
- Update institution information:
  - institutionName
  - averageChildren
  - licenseNumber
  - address
  - contactNumber
- Requires authentication

**PUT** `/api/user/account`
- Update account credentials:
  - email (optional)
  - currentPassword (required)
  - newPassword (optional)
- Requires authentication

## Frontend Integration

The frontend has been updated with:

1. **API Service Layer** (`src/services/api.js`):
   - Axios instance with interceptors
   - Automatic token attachment
   - 401 error handling

2. **Auth Service** (`src/services/authService.js`):
   - Login/logout functionality
   - Token management
   - User session handling

3. **User Service** (`src/services/userService.js`):
   - Profile fetching and updating
   - Account settings management

4. **Private Routes**:
   - Protected routes using `PrivateRoute` component
   - Automatic redirect to login for unauthenticated users

5. **Updated Components**:
   - Login form with backend integration
   - Settings page with profile/account management
   - Dashboard layout with logout functionality

## Running the Full Application

1. Start the backend:
```bash
cd backend
npm run dev
```

2. In a new terminal, start the frontend:
```bash
npm start
```

3. Access the application at `http://localhost:3000`

## Authentication Flow

1. User enters credentials on login page
2. Frontend sends POST request to `/api/auth/login`
3. Backend validates credentials and returns JWT token
4. Frontend stores token in localStorage
5. All subsequent API requests include the token in Authorization header
6. Backend validates token on protected routes

## Security Features

- Passwords are hashed using bcrypt
- JWT tokens expire after 30 days
- Protected routes require valid authentication
- Automatic logout on 401 errors
- CORS enabled for frontend communication

## Troubleshooting

### MongoDB Connection Issues
- Ensure MongoDB Atlas is accessible
- Check firewall/network settings
- Verify connection string in `.env`

### Authentication Errors
- Clear localStorage and try logging in again
- Ensure backend is running on port 5000
- Check for CORS errors in browser console

### Frontend-Backend Communication
- Verify backend URL in `src/services/api.js`
- Check network tab for API requests
- Ensure both services are running

## Development Tips

1. Use the seed script to reset the default user:
```bash
cd backend
npm run seed
```

2. Monitor backend logs for debugging
3. Use browser DevTools to inspect API calls
4. Check localStorage for stored tokens/user data

## Future Enhancements

- Add password reset functionality
- Implement refresh tokens
- Add user roles and permissions
- Enable file uploads for logos
- Add email notifications