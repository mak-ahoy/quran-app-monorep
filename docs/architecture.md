# Architecture Overview

This document provides a high-level architectural overview of all implementations in the Quran App Monorepo.

## System Architecture

### Common Architecture Pattern

All implementations follow a layered architecture:

```
┌─────────────────────────────────────┐
│          Frontend Layer             │
│   (React + Router + State Mgmt)     │
└──────────────┬──────────────────────┘
               │ HTTP/GraphQL
┌──────────────▼──────────────────────┐
│          API Layer                  │
│   (Express.js Middleware)           │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│       Business Logic Layer          │
│   (Controllers/Resolvers)           │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│        Data Access Layer            │
│   (ORM/ODM/Raw SQL)                 │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│         Database Layer              │
│      (MongoDB / MySQL)              │
└─────────────────────────────────────┘
```

## Implementation Architectures

### 1. REST + MongoDB (rest-mongodb)

```
┌──────────────┐
│ React Client │
└──────┬───────┘
       │ HTTP REST
┌──────▼────────────────────────┐
│  Express.js Server (8000)     │
│  ┌─────────────────────────┐  │
│  │   Routes                │  │
│  │   /login, /register     │  │
│  │   /get-users            │  │
│  │   /get-surahs           │  │
│  └──────────┬──────────────┘  │
│             │                 │
│  ┌──────────▼──────────────┐  │
│  │   Controllers           │  │
│  │   - User logic          │  │
│  │   - Content logic       │  │
│  └──────────┬──────────────┘  │
│             │                 │
│  ┌──────────▼──────────────┐  │
│  │   Mongoose ODM          │  │
│  │   - User model          │  │
│  │   - Schema validation   │  │
│  └──────────┬──────────────┘  │
└─────────────┼─────────────────┘
              │
┌─────────────▼─────────────────┐
│     MongoDB Database          │
│  Collection: users            │
└───────────────────────────────┘
```

**Key Characteristics:**
- Traditional MVC-like architecture
- RESTful endpoints with HTTP verbs
- Mongoose provides schema validation
- Simple, well-understood pattern

---

### 2. REST + MySQL (rest-mysql)

```
┌──────────────┐
│ React Client │
└──────┬───────┘
       │ HTTP REST
┌──────▼────────────────────────┐
│  Express.js Server (8000)     │
│  ┌─────────────────────────┐  │
│  │   Routes                │  │
│  └──────────┬──────────────┘  │
│             │                 │
│  ┌──────────▼──────────────┐  │
│  │   Controllers           │  │
│  │   (with SQL queries)    │  │
│  └──────────┬──────────────┘  │
│             │                 │
│  ┌──────────▼──────────────┐  │
│  │   mysql2 Driver         │  │
│  │   - Parameterized SQL   │  │
│  │   - Connection pool     │  │
│  └──────────┬──────────────┘  │
└─────────────┼─────────────────┘
              │
┌─────────────▼─────────────────┐
│     MySQL Database            │
│  Table: users                 │
│  (id, email, username, pwd)   │
└───────────────────────────────┘
```

**Key Characteristics:**
- Direct SQL query execution
- Full control over database operations
- Manual schema management
- Optimal performance for complex queries

---

### 3. REST + Sequelize (rest-sequelize)

```
┌──────────────┐
│ React Client │
└──────┬───────┘
       │ HTTP REST
┌──────▼────────────────────────┐
│  Express.js Server (8000)     │
│  ┌─────────────────────────┐  │
│  │   Routes                │  │
│  └──────────┬──────────────┘  │
│             │                 │
│  ┌──────────▼──────────────┐  │
│  │   Controllers           │  │
│  │   (ORM methods)         │  │
│  └──────────┬──────────────┘  │
│             │                 │
│  ┌──────────▼──────────────┐  │
│  │   Sequelize ORM         │  │
│  │   - User model          │  │
│  │   - Validations         │  │
│  │   - Migrations          │  │
│  └──────────┬──────────────┘  │
│             │                 │
│  ┌──────────▼──────────────┐  │
│  │   mysql2 Driver         │  │
│  └──────────┬──────────────┘  │
└─────────────┼─────────────────┘
              │
┌─────────────▼─────────────────┐
│     MySQL Database            │
│  Table: users                 │
└───────────────────────────────┘
```

**Key Characteristics:**
- ORM abstraction layer
- JavaScript-based queries
- Built-in migrations and validations
- Database-agnostic (can switch to PostgreSQL)

---

### 4. GraphQL + express-graphql (graphql-express)

```
┌──────────────┐
│ React Client │
└──────┬───────┘
       │ HTTP POST
       │ (GraphQL queries)
┌──────▼────────────────────────┐
│  Express.js Server (5000)     │
│  ┌─────────────────────────┐  │
│  │   /graphql endpoint     │  │
│  └──────────┬──────────────┘  │
│             │                 │
│  ┌──────────▼──────────────┐  │
│  │   express-graphql       │  │
│  │   - GraphiQL UI         │  │
│  └──────────┬──────────────┘  │
│             │                 │
│  ┌──────────▼──────────────┐  │
│  │   GraphQL Schema        │  │
│  │   - Type definitions    │  │
│  │   - Query/Mutation      │  │
│  └──────────┬──────────────┘  │
│             │                 │
│  ┌──────────▼──────────────┐  │
│  │   Resolvers             │  │
│  │   - Query handlers      │  │
│  │   - Mutation handlers   │  │
│  └──────────┬──────────────┘  │
│             │                 │
│  ┌──────────▼──────────────┐  │
│  │   Mongoose ODM          │  │
│  └──────────┬──────────────┘  │
└─────────────┼─────────────────┘
              │
┌─────────────▼─────────────────┐
│     MongoDB Database          │
└───────────────────────────────┘
```

**Key Characteristics:**
- Single /graphql endpoint
- Schema-first design
- Client-driven data fetching
- Simple GraphQL implementation

---

### 5. Apollo GraphQL (graphql-apollo)

```
┌─────────────────────────────┐
│  React Client               │
│  ┌──────────────────────┐   │
│  │  Apollo Client       │   │
│  │  - InMemory Cache    │   │
│  │  - Upload Link       │   │
│  └──────────┬───────────┘   │
│             │                │
│  ┌──────────▼───────────┐   │
│  │  Redux Store         │   │
│  │  - Auth state        │   │
│  │  - User state        │   │
│  └──────────────────────┘   │
└─────────────┬───────────────┘
              │ GraphQL/Multipart
┌─────────────▼────────────────────────┐
│  Express.js Server (9000)            │
│  ┌───────────────────────────────┐   │
│  │  /graphql endpoint            │   │
│  │  /api/images/:filename        │   │
│  └────────┬──────────────────────┘   │
│           │                          │
│  ┌────────▼──────────────────────┐   │
│  │  graphql-upload middleware    │   │
│  │  (file handling)              │   │
│  └────────┬──────────────────────┘   │
│           │                          │
│  ┌────────▼──────────────────────┐   │
│  │  Apollo Server 4              │   │
│  │  - CSRF protection            │   │
│  │  - Error handling             │   │
│  │  - Apollo Studio              │   │
│  └────────┬──────────────────────┘   │
│           │                          │
│  ┌────────▼──────────────────────┐   │
│  │  GraphQL Schema               │   │
│  │  - Upload scalar              │   │
│  │  - Extended types             │   │
│  └────────┬──────────────────────┘   │
│           │                          │
│  ┌────────▼──────────────────────┐   │
│  │  Resolvers                    │   │
│  │  - File upload logic          │   │
│  │  - Auth logic                 │   │
│  └────────┬──────────────────────┘   │
│           │                          │
│  ┌────────▼──────────────────────┐   │
│  │  Data Layer                   │   │
│  │  ┌───────────┐ ┌───────────┐  │   │
│  │  │ Mongoose  │ │ Sequelize │  │   │
│  │  └─────┬─────┘ └─────┬─────┘  │   │
│  └────────┼─────────────┼────────┘   │
└───────────┼─────────────┼────────────┘
            │             │
┌───────────▼──┐    ┌────▼──────────┐
│   MongoDB    │    │   MySQL       │
│  (Primary)   │    │  (Secondary)  │
└──────────────┘    └───────────────┘
```

**Key Characteristics:**
- Production-grade GraphQL server
- File upload support (multipart)
- Dual database architecture
- Redux + Apollo Client on frontend
- Static file serving
- Advanced error handling

---

## Data Flow Comparison

### REST API Data Flow

```
Client Request
    │
    ├─→ GET /get-users
    │   └─→ Returns: All user data (may over-fetch)
    │
    ├─→ POST /login
    │   └─→ Returns: User + token
    │
    └─→ GET /get-surahs
        └─→ Returns: All surah data

Multiple endpoints, fixed responses
```

### GraphQL Data Flow

```
Client Request
    │
    └─→ POST /graphql
        │
        ├─→ Query: { users { id username } }
        │   └─→ Returns: Only id and username (no over-fetch)
        │
        ├─→ Mutation: login(...)
        │   └─→ Returns: Exactly specified fields
        │
        └─→ Query: { getSurahs { chapters { name } } }
            └─→ Returns: Only chapter names

Single endpoint, client-specified responses
```

---

## Authentication Flow

### REST Implementations

```
1. POST /register { email, username, password }
   ↓
2. Hash password with bcrypt
   ↓
3. Save to database
   ↓
4. Generate JWT token
   ↓
5. Return { user, token }

6. Client stores token
   ↓
7. Subsequent requests include:
   Authorization: Bearer <token>
   ↓
8. Server verifies token
   ↓
9. Extracts user ID from token
   ↓
10. Fetches user from database
```

### GraphQL Implementations

```
1. Mutation: register(email, username, password)
   ↓
2. Resolver executes registration logic
   ↓
3. Returns { message, token, user }

4. Client stores token (localStorage or Redux)
   ↓
5. Apollo Client configured with auth link:
   headers: { Authorization: `Bearer ${token}` }
   ↓
6. Context in Apollo Server extracts user
   ↓
7. Available in all resolvers via context.user
```

---

## Database Schema Comparison

### User Model - All Implementations

**Mongoose (MongoDB):**
```javascript
{
  _id: ObjectId,
  email: String,
  username: String (unique),
  password: String (hashed),
  createdAt: Date,
  updatedAt: Date
}
```

**MySQL (Raw SQL):**
```sql
CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  email VARCHAR(255) NOT NULL,
  username VARCHAR(255) UNIQUE NOT NULL,
  password VARCHAR(255) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

**Sequelize (ORM):**
```javascript
{
  id: INTEGER (auto-increment),
  email: STRING,
  username: STRING (unique),
  password: STRING,
  createdAt: DATE,
  updatedAt: DATE
}
```

---

## Scalability Considerations

### REST Implementations
- **Horizontal Scaling**: Easy (stateless servers)
- **Caching**: HTTP caching works well
- **Load Balancing**: Standard HTTP load balancers
- **API Versioning**: Requires v1, v2 endpoints

### GraphQL Implementations
- **Horizontal Scaling**: Easy (stateless)
- **Caching**: Requires Apollo Client cache or CDN
- **Load Balancing**: Standard load balancers
- **Versioning**: Not needed (schema evolution)

### Database Scaling

**MongoDB:**
- Sharding for horizontal scaling
- Replica sets for read scaling
- Good for high write loads

**MySQL:**
- Read replicas for scaling reads
- Vertical scaling (more powerful server)
- Partitioning for large tables
- Good for complex queries and transactions

---

## Technology Decision Tree

```
Start
  │
  ├─→ Need flexible schema?
  │   ├─→ YES: MongoDB (rest-mongodb or graphql-*)
  │   └─→ NO: MySQL (rest-mysql or rest-sequelize)
  │
  ├─→ Need client-driven data fetching?
  │   ├─→ YES: GraphQL (graphql-express or graphql-apollo)
  │   └─→ NO: REST (rest-*)
  │
  ├─→ Need file uploads in GraphQL?
  │   ├─→ YES: Apollo (graphql-apollo)
  │   └─→ NO: express-graphql (graphql-express)
  │
  ├─→ Prefer ORM abstraction?
  │   ├─→ MongoDB: Use Mongoose
  │   ├─→ MySQL: Use Sequelize (rest-sequelize)
  │   └─→ Raw SQL: Use mysql2 (rest-mysql)
  │
  └─→ Production-ready GraphQL?
      ├─→ YES: Apollo (graphql-apollo)
      └─→ NO: express-graphql (graphql-express)
```

---

## Performance Comparison

| Metric | REST Mongo | REST MySQL | REST Sequelize | GraphQL Express | Apollo |
|--------|------------|------------|----------------|-----------------|--------|
| **Simple CRUD** | ⚡⚡⚡ | ⚡⚡⚡ | ⚡⚡ | ⚡⚡ | ⚡⚡ |
| **Complex Queries** | ⚡⚡ | ⚡⚡⚡ | ⚡⚡⚡ | ⚡⚡ | ⚡⚡ |
| **Nested Data** | ⚡⚡ | ⚡⚡⚡ | ⚡⚡⚡ | ⚡⚡⚡ | ⚡⚡⚡ |
| **File Uploads** | N/A | N/A | N/A | N/A | ⚡⚡⚡ |
| **Startup Time** | ⚡⚡⚡ | ⚡⚡⚡ | ⚡⚡ | ⚡⚡ | ⚡ |
| **Memory Usage** | ⚡⚡ | ⚡⚡⚡ | ⚡⚡ | ⚡⚡⚡ | ⚡ |

Legend: ⚡⚡⚡ Excellent | ⚡⚡ Good | ⚡ Acceptable

---

## Deployment Architectures

### Single Server Deployment
```
┌────────────────────────────┐
│   Load Balancer (Nginx)    │
└─────────────┬──────────────┘
              │
┌─────────────▼──────────────┐
│   Node.js Server           │
│   (Any implementation)     │
└─────────────┬──────────────┘
              │
┌─────────────▼──────────────┐
│   Database                 │
│   (MongoDB or MySQL)       │
└────────────────────────────┘
```

### Microservices Deployment
```
┌────────────────────┐
│   API Gateway      │
└────────┬───────────┘
         │
    ┌────┴────┬──────────┐
    │         │          │
┌───▼───┐ ┌──▼──┐  ┌───▼────┐
│ REST  │ │ GQL │  │ Apollo │
│Service│ │Svc  │  │  Svc   │
└───┬───┘ └──┬──┘  └───┬────┘
    │        │         │
┌───▼────┬───▼───┬────▼─────┐
│MongoDB │MongoDB│   MySQL  │
└────────┴───────┴──────────┘
```

---

## Summary

This monorepo demonstrates:

1. **API Paradigms**: REST vs GraphQL
2. **Database Types**: NoSQL (MongoDB) vs SQL (MySQL)
3. **Data Access**: Raw SQL vs ORMs (Mongoose, Sequelize)
4. **GraphQL Servers**: Simple (express-graphql) vs Production (Apollo)
5. **Advanced Features**: File uploads, dual databases, state management

Each architecture has trade-offs. The choice depends on:
- Project requirements
- Team expertise
- Scalability needs
- Performance requirements
- Development speed priorities

Use this monorepo to understand these trade-offs and make informed architectural decisions for your projects.
