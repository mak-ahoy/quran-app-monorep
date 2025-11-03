# GraphQL API with express-graphql

A GraphQL API implementation using Express.js and express-graphql middleware.

## Overview

This implementation demonstrates GraphQL fundamentals using `express-graphql`, a lightweight GraphQL middleware for Express. It's ideal for learning GraphQL concepts without the complexity of a full-featured GraphQL server.

## Tech Stack

- **Runtime**: Node.js
- **Framework**: Express.js 4.19.2
- **GraphQL**: express-graphql 0.12.0, graphql 16.9.0
- **Alternative**: graphql-http 1.22.1
- **Database**: MongoDB
- **ODM**: Mongoose 8.4.4
- **Authentication**: JWT (jsonwebtoken 9.0.2)
- **Password Hashing**: bcryptjs

## Features

- Single GraphQL endpoint
- GraphiQL interactive playground
- Schema-first design
- Type-safe queries and mutations
- MongoDB integration
- JWT authentication
- Introspection support

## Installation

```bash
# From monorepo root
npm install --workspace=backends/graphql-express

# Or from this directory
npm install
```

## Configuration

Create a `config.env` file:

```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/quran-app-graphql
JWT_SECRET=your_jwt_secret_key
NODE_ENV=development
```

## Database Setup

1. Install MongoDB
2. Database and collections are auto-created
3. User schema same as REST MongoDB implementation

## Running the Server

```bash
# Development mode
npm run dev:graphql-express

# Production mode
npm start
```

Server runs on `http://localhost:5000`

**GraphQL Endpoint**: `http://localhost:5000/graphql`
**GraphiQL Playground**: `http://localhost:5000/graphql` (browser)

## GraphQL Schema

```graphql
# Types
type User {
  id: ID!
  email: String!
  username: String!
}

type LoginResponse {
  message: String!
  token: String!
  user: User!
}

type GetSurahsResponse {
  chapters: [Chapter!]!
}

type Chapter {
  id: Int!
  revelation_place: String!
  name_complex: String!
  name_simple: String!
  verses_count: Int!
  pages: [Int!]!
}

type Verse {
  id: Int!
  verse_number: Int!
  verse_key: String!
  text_uthmani: String!
}

type GetSurahVerseResponse {
  verses: [Verse!]!
}

# Queries
type Query {
  users: [User!]!
  user(id: ID!): User
  getSurahs: GetSurahsResponse!
  getSurahVerses(number: Int!): GetSurahVerseResponse!
}

# Mutations
type Mutation {
  register(
    email: String!
    username: String!
    password: String!
  ): LoginResponse!

  login(
    username: String!
    password: String!
  ): LoginResponse!

  updateUser(
    id: ID!
    email: String!
    username: String!
  ): User!

  deleteUser(id: ID!): String!
}
```

## Example Queries

### Register User
```graphql
mutation {
  register(
    email: "user@example.com"
    username: "johndoe"
    password: "password123"
  ) {
    message
    token
    user {
      id
      email
      username
    }
  }
}
```

### Login
```graphql
mutation {
  login(
    username: "johndoe"
    password: "password123"
  ) {
    message
    token
    user {
      id
      username
    }
  }
}
```

### Get All Users
```graphql
query {
  users {
    id
    email
    username
  }
}
```

### Get Specific User
```graphql
query {
  user(id: "507f1f77bcf86cd799439011") {
    id
    email
    username
  }
}
```

### Get Surahs
```graphql
query {
  getSurahs {
    chapters {
      id
      name_simple
      verses_count
      revelation_place
    }
  }
}
```

### Get Surah Verses
```graphql
query {
  getSurahVerses(number: 1) {
    verses {
      verse_number
      text_uthmani
    }
  }
}
```

### Update User
```graphql
mutation {
  updateUser(
    id: "507f1f77bcf86cd799439011"
    email: "newemail@example.com"
    username: "newusername"
  ) {
    id
    email
    username
  }
}
```

### Delete User
```graphql
mutation {
  deleteUser(id: "507f1f77bcf86cd799439011")
}
```

## GraphQL Setup

### Schema Definition
```javascript
// schema.js or in index.js
const { buildSchema } = require('graphql');

const schema = buildSchema(`
  type User {
    id: ID!
    email: String!
    username: String!
  }

  type Query {
    users: [User!]!
  }

  type Mutation {
    register(email: String!, username: String!, password: String!): LoginResponse!
  }
`);
```

### Resolvers
```javascript
const root = {
  users: async () => {
    return await User.find();
  },

  register: async ({ email, username, password }) => {
    const hashedPassword = await bcrypt.hash(password, 10);
    const user = await User.create({ email, username, password: hashedPassword });
    const token = jwt.sign({ id: user._id }, process.env.JWT_SECRET);

    return {
      message: 'User registered successfully',
      token,
      user
    };
  }
};
```

### Express Integration
```javascript
const { graphqlHTTP } = require('express-graphql');

app.use('/graphql', graphqlHTTP({
  schema: schema,
  rootValue: root,
  graphiql: true, // Enable GraphiQL playground
  customFormatErrorFn: (error) => ({
    message: error.message,
    locations: error.locations,
    path: error.path
  })
}));
```

## Project Structure

```
graphql-express/
├── index.js                # GraphQL server setup
├── app.js                  # Express setup (alternative)
├── config.env              # Environment variables
├── db/
│   └── connect_db.js       # MongoDB connection
├── models/
│   └── user.js             # Mongoose User model
├── controllers/
│   ├── user.js             # User logic
│   └── content.js          # Quran content logic
├── routes/
│   └── user.js             # Fallback REST routes
├── package.json
└── README.md
```

## GraphQL vs REST Comparison

| Aspect | GraphQL (This) | REST |
|--------|----------------|------|
| **Endpoints** | Single `/graphql` | Multiple (`/users`, `/surahs`) |
| **Data Fetching** | Client specifies fields | Fixed response structure |
| **Over-fetching** | No | Yes |
| **Under-fetching** | No | Yes (may need multiple requests) |
| **Versioning** | Not needed (schema evolution) | API versioning (v1, v2) |
| **Documentation** | Auto-generated (introspection) | Manual (Swagger, etc.) |
| **Caching** | Complex (needs Apollo Client) | Simple (HTTP caching) |
| **Learning Curve** | Steeper | Gentle |

## GraphQL Benefits

✅ **Flexible Queries**: Client requests exactly what it needs
✅ **Single Request**: Fetch related data in one query
✅ **Strong Typing**: Schema defines all types
✅ **Introspection**: Self-documenting API
✅ **No Over-fetching**: Only requested fields are returned
✅ **GraphiQL**: Interactive API exploration

## GraphQL Challenges

❌ **Caching**: HTTP caching doesn't work well
❌ **Complexity**: More complex than REST for simple CRUD
❌ **File Uploads**: Not native (need multipart spec)
❌ **Learning Curve**: New concepts (schema, resolvers, etc.)
❌ **N+1 Problem**: Can cause performance issues without DataLoader

## express-graphql vs Apollo Server

| Feature | express-graphql (This) | Apollo Server |
|---------|------------------------|---------------|
| **Setup** | Simple | More configuration |
| **File Uploads** | Not supported | Built-in support |
| **Subscriptions** | Manual setup | Built-in |
| **Caching** | None | Built-in |
| **Playground** | GraphiQL | Apollo Studio |
| **Error Handling** | Basic | Advanced |
| **Performance Monitoring** | None | Apollo Studio |
| **Federation** | No | Yes |
| **Best For** | Learning, small APIs | Production apps |

## Authentication in GraphQL

### Context-based Auth
```javascript
app.use('/graphql', graphqlHTTP(req => ({
  schema: schema,
  rootValue: root,
  context: {
    user: req.user, // From auth middleware
    token: req.headers.authorization
  },
  graphiql: true
})));
```

### Resolver-level Auth
```javascript
const root = {
  users: async (args, context) => {
    // Check authentication
    if (!context.user) {
      throw new Error('Not authenticated');
    }

    return await User.find();
  }
};
```

## Error Handling

```javascript
const root = {
  login: async ({ username, password }) => {
    const user = await User.findOne({ username });

    if (!user) {
      throw new Error('User not found');
    }

    const isValid = await bcrypt.compare(password, user.password);

    if (!isValid) {
      throw new Error('Invalid password');
    }

    // ... return success
  }
};
```

GraphQL errors response:
```json
{
  "errors": [
    {
      "message": "User not found",
      "locations": [{ "line": 2, "column": 3 }],
      "path": ["login"]
    }
  ]
}
```

## Testing GraphQL API

### Using curl
```bash
curl -X POST http://localhost:5000/graphql \
  -H "Content-Type: application/json" \
  -d '{"query": "{ users { id username } }"}'
```

### Using JavaScript (fetch)
```javascript
const response = await fetch('http://localhost:5000/graphql', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    query: `
      query {
        users {
          id
          username
        }
      }
    `
  })
});

const data = await response.json();
```

## Common GraphQL Patterns

### Aliases
```graphql
query {
  user1: user(id: "123") {
    username
  }
  user2: user(id: "456") {
    username
  }
}
```

### Fragments
```graphql
fragment UserInfo on User {
  id
  email
  username
}

query {
  users {
    ...UserInfo
  }
}
```

### Variables
```graphql
query GetUser($userId: ID!) {
  user(id: $userId) {
    username
  }
}

# Variables:
# { "userId": "507f1f77bcf86cd799439011" }
```

## When to Use This Implementation

**Use express-graphql When:**
- Learning GraphQL fundamentals
- Building simple GraphQL APIs
- Don't need advanced features (uploads, subscriptions)
- Want minimal setup and dependencies
- Prototyping GraphQL schemas

**Upgrade to Apollo When:**
- Building production GraphQL APIs
- Need file uploads, subscriptions
- Want performance monitoring
- Require GraphQL federation
- Need advanced caching strategies

## Next Steps

- **Try Apollo**: See `backends/graphql-apollo` for production features
- **Add DataLoader**: Solve N+1 query problem
- **Implement Subscriptions**: Real-time updates (requires upgrade to graphql-ws)
- **Add Pagination**: Implement cursor-based pagination

## Resources

- [GraphQL Docs](https://graphql.org/learn/)
- [express-graphql GitHub](https://github.com/graphql/express-graphql)
- [GraphQL Best Practices](https://graphql.org/learn/best-practices/)

## License

MIT
