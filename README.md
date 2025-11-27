# Blood Donation Website

A modern blood donation website with a complete backend system for user authentication and management.

## Features

- 🎨 Modern, responsive design with smooth animations
- 🔐 User authentication (Sign Up / Sign In)
- 🔒 Secure password hashing with bcrypt
- 🎫 JWT token-based authentication
- 💾 JSON-based database storage
- 🚀 RESTful API endpoints
- ✨ Beautiful UI with gradients and animations
- 💬 Feedback wall with optional photo uploads

## Tech Stack

### Frontend
- HTML5
- CSS3 (with modern features like gradients, animations, shadows)
- Vanilla JavaScript

### Backend
- Node.js
- Express.js
- bcryptjs (for password hashing)
- jsonwebtoken (for JWT authentication)
- multer (for handling feedback photo uploads)
- JSON file storage (simple database)

## Installation

1. **Clone or download this repository**

2. **Install Node.js dependencies:**
   ```bash
   npm install
   ```

3. **Start the server:**
   ```bash
   npm start
   ```
   
   Or for development with auto-reload:
   ```bash
   npm run dev
   ```

4. **Open your browser:**
   Navigate to `http://localhost:3000`

## Project Structure

```
Blood-Donation-Website-main/
├── index.html          # Home page
├── signup.html         # Sign up page
├── signin.html         # Sign in page
├── page2.html          # Products page
├── page3.html          # Donors page
├── page4.html          # About page
├── style.css           # Main stylesheet
├── server.js           # Express backend server
├── package.json        # Node.js dependencies
├── database.json       # JSON database (auto-created)
├── js/
│   ├── auth.js         # Authentication functions
│   └── main.js         # Main page functions
└── README.md           # This file
```

## API Endpoints

### POST `/api/signup`
Register a new user.

**Request Body:**
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123",
  "passwordReEnter": "password123"
}
```

**Response:**
```json
{
  "success": true,
  "message": "User registered successfully",
  "token": "jwt_token_here",
  "user": {
    "id": "1234567890",
    "name": "John Doe",
    "email": "john@example.com"
  }
}
```

### POST `/api/signin`
Sign in an existing user.

**Request Body:**
```json
{
  "email": "john@example.com",
  "password": "password123"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Sign in successful",
  "token": "jwt_token_here",
  "user": {
    "id": "1234567890",
    "name": "John Doe",
    "email": "john@example.com"
  }
}
```

### GET `/api/profile`
Get user profile (requires authentication).

**Headers:**
```
Authorization: Bearer <token>
```

### GET `/api/users`
Get all users (for admin purposes).

### POST `/api/feedback`
Submit a feedback story with an optional photo.

**Body:** `multipart/form-data`

- `name` (string, required)
- `message` (string, required)
- `photo` (file, optional, jpg/png/webp)

### GET `/api/feedback`
Fetch all feedback entries (newest first).

## Design Improvements

The website now features:

- ✨ Modern gradient backgrounds
- 🎭 Smooth hover animations
- 💫 Fade-in animations for content
- 🎨 Enhanced button styles with shadows
- 📱 Improved form styling
- 🔄 Better navigation with sticky header
- 🎯 Visual feedback for user actions

## Security Features

- Passwords are hashed using bcrypt
- JWT tokens for secure authentication
- Input validation on both frontend and backend
- CORS enabled for API access

## Development

To run in development mode with auto-reload:

```bash
npm run dev
```

Make sure you have `nodemon` installed globally or as a dev dependency.

## Notes

- The database is stored in `database.json` file
- JWT secret key should be changed in production (currently in `server.js`)
- The server runs on port 3000 by default
- All static files are served from the root directory

## Future Enhancements

- [ ] Add blood donation request feature
- [ ] Add donor search functionality
- [ ] Add email notifications
- [ ] Add admin dashboard
- [ ] Migrate to a proper database (MongoDB/PostgreSQL)
- [ ] Add password reset functionality
- [ ] Add user profile pages
- [ ] Add admin moderation for feedback stories

## License

ISC

## Contributing

Feel free to submit issues and enhancement requests!
