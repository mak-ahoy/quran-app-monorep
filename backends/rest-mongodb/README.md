# REST API with MongoDB & Mongoose

A RESTful API implementation using Express.js and MongoDB with Mongoose ODM.

## Overview

This implementation demonstrates a traditional REST API architecture with MongoDB as the database and Mongoose for object modeling. It's the foundational implementation that other versions build upon.

## Tech Stack

- **Runtime**: Node.js
- **Framework**: Express.js 4.19.2
- **Database**: MongoDB
- **ODM**: Mongoose 8.4.4
- **Authentication**: JWT (jsonwebtoken 9.0.2)
- **Password Hashing**: bcryptjs 2.4.3
- **External API**: Axios 1.7.2 (for Quran.com API)

## Features

- User registration and authentication
- JWT-based authorization
- CRUD operations for users
- Integration with Quran.com API for Surah and verse data
- CORS enabled for cross-origin requests
- MongoDB connection with Mongoose ODM
- Fallback MySQL connection support

## Installation

```bash
# From monorepo root
npm install --workspace=backends/rest-mongodb

# Or from this directory
npm install
```

## Configuration

Create a `config.env` file in this directory:

```env
PORT=8000
MONGO_URI=mongodb://localhost:27017/quran-app
JWT_SECRET=your_jwt_secret_key_here
NODE_ENV=development
```

## Database Setup

1. Install MongoDB locally or use MongoDB Atlas
2. Create a database named `quran-app`
3. The User collection will be created automatically on first use

### User Schema

```javascript
{
  email: String (required),
  username: String (required, unique),
  password: String (required, hashed)
}
```

## Running the Server

```bash
# Development mode (from monorepo root)
npm run dev:rest-mongodb

# Or from this directory
npm run dev

# Production mode
npm start
```

Server runs on `http://localhost:8000`

## API Endpoints

### Authentication

**Register**
```http
POST /register
Content-Type: application/json

{
  "email": "user@example.com",
  "username": "johndoe",
  "password": "password123"
}

Response: 201 Created
{
  "message": "User registered successfully",
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "email": "user@example.com",
    "username": "johndoe"
  },
  "token": "eyJhbGciOiJIUzI1NiIs..."
}
```

**Login**
```http
POST /login
Content-Type: application/json

{
  "username": "johndoe",
  "password": "password123"
}

Response: 200 OK
{
  "message": "Login successful",
  "user": { ... },
  "token": "eyJhbGciOiJIUzI1NiIs..."
}
```

### User Management

**Get All Users** (Requires authentication)
```http
GET /get-users
Authorization: Bearer <token>

Response: 200 OK
{
  "users": [
    {
      "id": "507f1f77bcf86cd799439011",
      "email": "user@example.com",
      "username": "johndoe"
    }
  ]
}
```

**Update User**
```http
PATCH /update-user
Authorization: Bearer <token>
Content-Type: application/json

{
  "id": "507f1f77bcf86cd799439011",
  "email": "newemail@example.com",
  "username": "newusername"
}

Response: 200 OK
{
  "message": "User updated successfully",
  "user": { ... }
}
```

**Delete User**
```http
DELETE /delete-user/:id
Authorization: Bearer <token>

Response: 200 OK
{
  "message": "User deleted successfully"
}
```

### Quran Content

**Get All Surahs**
```http
GET /get-surahs

Response: 200 OK
{
  "chapters": [
    {
      "id": 1,
      "revelation_place": "makkah",
      "name_complex": "Al-Fātiĥah",
      "name_simple": "Al-Fatihah",
      "verses_count": 7,
      "pages": [1, 1]
    },
    ...
  ]
}
```

**Get Surah Verses**
```http
POST /get-surahs/surah-info
Content-Type: application/json

{
  "surahNumber": 1
}

Response: 200 OK
{
  "verses": [
    {
      "id": 1,
      "verse_number": 1,
      "verse_key": "1:1",
      "text_uthmani": "بِسْمِ ٱللَّهِ ٱلرَّحْمَـٰنِ ٱلرَّحِيمِ",
      ...
    },
    ...
  ]
}
```

## Project Structure

```
rest-mongodb/
├── app.js                  # Main Express application
├── api/
│   └── index.js           # Alternative entry point
├── config.env             # Environment variables
├── db/
│   ├── connect_db.js      # MongoDB connection
│   └── connect_mysql.js   # MySQL fallback connection
├── models/
│   └── user.js            # Mongoose User model
├── controllers/
│   ├── user.js            # User-related logic
│   └── content.js         # Quran content logic
├── routes/
│   └── user.js            # Route definitions
├── package.json
└── README.md
```

## Key Files

### app.js
Main application entry point that:
- Configures Express middleware
- Sets up CORS
- Connects to MongoDB
- Registers routes
- Starts the server

### models/user.js
Mongoose schema defining the User model:
```javascript
const userSchema = new mongoose.Schema({
    email: { type: String, required: true },
    username: { type: String, required: true, unique: true },
    password: { type: String, required: true }
});
```

### controllers/user.js
Business logic for user operations:
- `register()` - Create new user with hashed password
- `login()` - Authenticate user and generate JWT
- `getUsers()` - Fetch all users
- `updateUser()` - Update user information
- `deleteUser()` - Remove user from database

### controllers/content.js
Quran content logic using Axios to fetch from external API:
- `getSurahs()` - Fetch all chapters
- `getSurahInfo()` - Fetch verses for specific chapter

## Authentication Flow

1. User registers with email, username, password
2. Password is hashed using bcryptjs (10 salt rounds)
3. User is saved to MongoDB
4. JWT token is generated with user ID
5. Token is returned to client
6. Client includes token in Authorization header for protected routes
7. Server verifies token using JWT secret

## External API Integration

This implementation uses the Quran.com API:
- **Base URL**: https://api.quran.com/api/v4
- **Endpoints**:
  - `/chapters` - List all chapters
  - `/verses/by_chapter/:number` - Get verses for a chapter

## Error Handling

Errors are handled with try-catch blocks and return appropriate HTTP status codes:
- `200` - Success
- `201` - Created
- `400` - Bad Request (validation errors)
- `401` - Unauthorized (invalid credentials)
- `404` - Not Found
- `500` - Internal Server Error

## Environment Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `PORT` | Server port | 8000 |
| `MONGO_URI` | MongoDB connection string | mongodb://localhost:27017/quran-app |
| `JWT_SECRET` | Secret key for JWT | your_secret_key |
| `NODE_ENV` | Environment | development/production |

## Development Tips

1. **MongoDB Connection Issues**: Ensure MongoDB is running locally or your Atlas connection string is correct
2. **CORS Errors**: Frontend must run on allowed origin (default: http://localhost:3000)
3. **JWT Debugging**: Use jwt.io to decode tokens
4. **Testing**: Use Postman or Thunder Client for API testing

## Comparison with Other Implementations

| Aspect | This (MongoDB) | MySQL | Sequelize |
|--------|----------------|-------|-----------|
| Database | MongoDB | MySQL | MySQL |
| Data Layer | Mongoose ODM | Raw SQL (mysql2) | Sequelize ORM |
| Schema | Flexible | Rigid (SQL) | Rigid (ORM) |
| Queries | Mongoose methods | SQL strings | ORM methods |
| Best For | Flexible data | Direct SQL control | SQL with ORM |

## Next Steps

To explore other implementations:
- **GraphQL**: Try `backends/graphql-express` or `backends/graphql-apollo`
- **SQL**: Try `backends/rest-mysql` or `backends/rest-sequelize`
- **Production GraphQL**: Try `backends/graphql-apollo` with file uploads

## License

MIT
