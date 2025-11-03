# REST API with MySQL (Raw SQL)

A RESTful API implementation using Express.js with raw MySQL queries via mysql2.

## Overview

This implementation demonstrates direct SQL query execution without an ORM layer. It provides full control over database operations and query optimization, making it ideal for understanding SQL fundamentals and performance tuning.

## Tech Stack

- **Runtime**: Node.js
- **Framework**: Express.js 4.19.2
- **Database**: MySQL
- **MySQL Driver**: mysql2 3.10.2
- **Authentication**: JWT (jsonwebtoken 9.0.2)
- **Password Hashing**: bcrypt 5.1.1
- **Fallback**: Mongoose 8.4.4 (MongoDB support)

## Features

- Direct SQL query execution with mysql2
- Parameterized queries for SQL injection prevention
- User authentication with JWT
- CRUD operations using raw SQL
- MySQL connection pooling
- Async/await with Promises

## Installation

```bash
# From monorepo root
npm install --workspace=backends/rest-mysql

# Or from this directory
npm install
```

## Configuration

Create a `config.env` file:

```env
PORT=8000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=quran_app
JWT_SECRET=your_jwt_secret_key
NODE_ENV=development
```

## Database Setup

1. Install MySQL locally or use a cloud provider

2. Create the database:
```sql
CREATE DATABASE quran_app;
USE quran_app;
```

3. Create the users table:
```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    email VARCHAR(255) NOT NULL,
    username VARCHAR(255) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

## Running the Server

```bash
# Development mode
npm run dev:rest-mysql

# Production mode
npm start
```

Server runs on `http://localhost:8000`

## API Endpoints

Same as REST MongoDB implementation. See [REST MongoDB README](../rest-mongodb/README.md#api-endpoints).

## SQL Query Examples

### Register User
```javascript
const [result] = await connection.execute(
    'INSERT INTO users (email, username, password) VALUES (?, ?, ?)',
    [email, username, hashedPassword]
);
// result.insertId contains the new user ID
```

### Login (Find User)
```javascript
const [rows] = await connection.execute(
    'SELECT * FROM users WHERE username = ?',
    [username]
);
const user = rows[0];
```

### Get All Users
```javascript
const [rows] = await connection.execute(
    'SELECT id, email, username, created_at FROM users'
);
// rows is an array of user objects
```

### Update User
```javascript
await connection.execute(
    'UPDATE users SET email = ?, username = ? WHERE id = ?',
    [email, username, id]
);
```

### Delete User
```javascript
await connection.execute(
    'DELETE FROM users WHERE id = ?',
    [id]
);
```

## Project Structure

```
rest-mysql/
├── app.js                 # Main Express application
├── api/
│   └── index.js          # Alternative entry point
├── config.env            # Environment variables
├── db/
│   ├── connect_mysql.js  # MySQL connection setup
│   └── connect_db.js     # MongoDB fallback
├── controllers/
│   ├── user.js           # User operations with SQL
│   └── content.js        # Quran content logic
├── routes/
│   └── user.js           # Route definitions
├── package.json
└── README.md
```

## Key Differences from MongoDB Version

| Aspect | MySQL (This) | MongoDB |
|--------|--------------|---------|
| **Queries** | Raw SQL strings | Mongoose methods |
| **Schema** | Enforced by MySQL | Flexible (Mongoose schema) |
| **ID Type** | Auto-increment integer | ObjectId (24-char hex) |
| **Syntax** | SQL (INSERT, SELECT, UPDATE, DELETE) | JavaScript methods (create, find, update, delete) |
| **Joins** | Native SQL JOINs | $lookup aggregation |
| **Transactions** | ACID compliant | Limited support |

## MySQL Connection

### Basic Connection
```javascript
const mysql = require('mysql2');

const connection = mysql.createConnection({
    host: process.env.DB_HOST,
    user: process.env.DB_USER,
    password: process.env.DB_PASSWORD,
    database: process.env.DB_NAME
});

connection.connect((err) => {
    if (err) throw err;
    console.log('Connected to MySQL');
});
```

### Connection Pool (Recommended for Production)
```javascript
const pool = mysql.createPool({
    host: process.env.DB_HOST,
    user: process.env.DB_USER,
    password: process.env.DB_PASSWORD,
    database: process.env.DB_NAME,
    waitForConnections: true,
    connectionLimit: 10,
    queueLimit: 0
});

const promisePool = pool.promise();
```

## Security Considerations

### 1. SQL Injection Prevention
Always use parameterized queries:

**GOOD:**
```javascript
connection.execute(
    'SELECT * FROM users WHERE username = ?',
    [username]
);
```

**BAD:**
```javascript
connection.execute(
    `SELECT * FROM users WHERE username = '${username}'`
);
// Vulnerable to SQL injection!
```

### 2. Password Storage
Passwords are hashed using bcrypt before storage:
```javascript
const hashedPassword = await bcrypt.hash(password, 10);
```

### 3. Input Validation
Validate all user inputs before database operations.

## Performance Tips

1. **Use Connection Pooling**: Reuse connections for better performance
2. **Index Frequently Queried Columns**:
   ```sql
   CREATE INDEX idx_username ON users(username);
   ```
3. **Use EXPLAIN**: Analyze query performance
   ```sql
   EXPLAIN SELECT * FROM users WHERE username = 'johndoe';
   ```
4. **Limit Result Sets**: Use `LIMIT` for pagination
   ```sql
   SELECT * FROM users LIMIT 10 OFFSET 20;
   ```

## Error Handling

MySQL-specific errors:
- **ER_DUP_ENTRY**: Duplicate key violation (e.g., username already exists)
- **ER_NO_SUCH_TABLE**: Table doesn't exist
- **ER_ACCESS_DENIED_ERROR**: Authentication failed
- **ECONNREFUSED**: Can't connect to MySQL server

Example error handling:
```javascript
try {
    const [result] = await connection.execute(query, params);
} catch (error) {
    if (error.code === 'ER_DUP_ENTRY') {
        return res.status(400).json({ error: 'Username already exists' });
    }
    console.error(error);
    res.status(500).json({ error: 'Database error' });
}
```

## Migrations

For schema changes, create migration scripts:

```javascript
// migrations/001_add_email_index.js
async function up(connection) {
    await connection.execute(
        'CREATE INDEX idx_email ON users(email)'
    );
}

async function down(connection) {
    await connection.execute(
        'DROP INDEX idx_email ON users'
    );
}
```

## When to Use This Implementation

**Use Raw SQL (MySQL) When:**
- You need maximum performance
- Complex queries with JOINs are common
- You're comfortable writing SQL
- Working with existing MySQL databases
- Fine-grained query optimization is required

**Use ORM (Sequelize) When:**
- Rapid development is priority
- Team prefers abstraction over raw SQL
- Need to support multiple databases
- Want built-in migration tools

## Advantages

✅ **Full Control**: Write optimized SQL queries
✅ **Performance**: No ORM overhead
✅ **Transparency**: Know exactly what queries execute
✅ **Debugging**: SQL queries are visible
✅ **Learning**: Great for understanding SQL

## Disadvantages

❌ **More Code**: More boilerplate than ORMs
❌ **Manual Migrations**: No automated schema management
❌ **SQL Injection Risk**: Must be careful with parameterization
❌ **Database Lock-in**: Harder to switch databases

## Next Steps

- **Try Sequelize**: See `backends/rest-sequelize` for ORM approach
- **GraphQL**: Try `backends/graphql-apollo` for GraphQL with MySQL
- **Add Transactions**: Implement multi-step operations with rollback

## License

MIT
