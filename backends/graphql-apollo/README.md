# Apollo GraphQL Server (Production-Ready)

A production-grade GraphQL API using Apollo Server 4 with advanced features including file uploads, multiple database support, and comprehensive error handling.

## Overview

This is the most advanced implementation in the monorepo, showcasing production-ready GraphQL with Apollo Server 4. It demonstrates enterprise-level features including multipart file uploads, dual database support (MongoDB + MySQL with Sequelize), and integration with Redux Toolkit on the frontend.

## Tech Stack

- **Runtime**: Node.js
- **Framework**: Express.js 4.19.2
- **GraphQL Server**: Apollo Server 4.10.5
- **GraphQL**: graphql 16.9.0
- **File Upload**: graphql-upload 16.0.2
- **Databases**: MongoDB + MySQL
- **ORMs**: Mongoose 8.4.4 + Sequelize 6.37.3
- **MySQL Driver**: mysql2 3.10.2
- **Authentication**: JWT (jsonwebtoken 9.0.2)
- **Password Hashing**: bcrypt 5.1.1

## Features

✨ **Production Features:**
- Apollo Server 4 (latest)
- GraphQL file uploads (multipart)
- Profile image upload & serving
- Dual database support (MongoDB + MySQL)
- Both Mongoose and Sequelize ORMs
- Apollo Studio integration
- Comprehensive error handling
- Static file serving
- CORS configuration
- Redux Toolkit frontend

## Installation

```bash
# From monorepo root
npm install --workspace=backends/graphql-apollo

# Or from this directory
npm install
```

## Configuration

Create a `config.env` file:

```env
PORT=9000
MONGO_URI=mongodb://localhost:27017/quran-app-apollo
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=quran_app_apollo
JWT_SECRET=your_jwt_secret_key
NODE_ENV=development
```

## Database Setup

### MongoDB
```bash
# Start MongoDB locally
mongod

# Database auto-created on first connection
```

### MySQL
```sql
CREATE DATABASE quran_app_apollo;
```

Tables are auto-created via Sequelize sync.

## Running the Server

```bash
# Development mode
npm run dev:graphql-apollo

# Production mode
npm start
```

Server runs on `http://localhost:9000`

**GraphQL Endpoint**: `http://localhost:9000/graphql`
**Apollo Studio**: `http://localhost:9000/graphql` (browser)
**Image API**: `http://localhost:9000/api/images/:filename`

## GraphQL Schema

```graphql
# Scalar for file uploads
scalar Upload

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

type UploadResponse {
  success: Boolean!
  message: String!
  filename: String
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

  uploadProfileImage(file: Upload!): UploadResponse!
}
```

## File Upload Feature

### Schema Definition
```javascript
// graphql/schema.js
const typeDefs = `#graphql
  scalar Upload

  type UploadResponse {
    success: Boolean!
    message: String!
    filename: String
  }

  type Mutation {
    uploadProfileImage(file: Upload!): UploadResponse!
  }
`;
```

### Resolver Implementation
```javascript
// graphql/resolvers.js
const { saveImage } = require('../utils/save_image');

const resolvers = {
  Mutation: {
    uploadProfileImage: async (_, { file }) => {
      try {
        const { createReadStream, filename, mimetype } = await file;

        // Validate file type
        if (!mimetype.startsWith('image/')) {
          throw new Error('File must be an image');
        }

        // Save image
        const savedFilename = await saveImage(createReadStream, filename);

        return {
          success: true,
          message: 'Image uploaded successfully',
          filename: savedFilename
        };
      } catch (error) {
        return {
          success: false,
          message: error.message
        };
      }
    }
  }
};
```

### Apollo Server Configuration
```javascript
// app.js
const { ApolloServer } = require('@apollo/server');
const { expressMiddleware } = require('@apollo/server/express4');
const graphqlUploadExpress = require('graphql-upload/graphqlUploadExpress.js');

const server = new ApolloServer({
  typeDefs,
  resolvers,
  csrfPrevention: false,
  introspection: true,
  plugins: []
});

await server.start();

// File upload middleware (before Apollo middleware)
app.use(
  '/graphql',
  graphqlUploadExpress({
    maxFileSize: 10000000, // 10 MB
    maxFiles: 10
  })
);

// Apollo middleware
app.use(
  '/graphql',
  cors(),
  express.json(),
  expressMiddleware(server)
);
```

### File Upload Query Example

```graphql
mutation UploadProfileImage($file: Upload!) {
  uploadProfileImage(file: $file) {
    success
    message
    filename
  }
}
```

**Frontend (React with Apollo Client):**
```javascript
import { useMutation, gql } from '@apollo/client';

const UPLOAD_IMAGE = gql`
  mutation UploadProfileImage($file: Upload!) {
    uploadProfileImage(file: $file) {
      success
      message
      filename
    }
  }
`;

function UploadComponent() {
  const [uploadImage] = useMutation(UPLOAD_IMAGE);

  const handleUpload = (event) => {
    const file = event.target.files[0];

    uploadImage({
      variables: { file }
    }).then(({ data }) => {
      console.log('Uploaded:', data.uploadProfileImage.filename);
    });
  };

  return <input type="file" onChange={handleUpload} />;
}
```

## Static Image Serving

**Endpoint:** `GET /api/images/:filename`

```javascript
// app.js
app.get('/api/images/:filename', (req, res) => {
    const { filename } = req.params;
    const filepath = path.join(__dirname, 'uploads', 'profile_images', filename);

    if (fs.existsSync(filepath)) {
        res.sendFile(filepath);
    } else {
        res.status(404).json({ error: 'Image not found' });
    }
});
```

**Usage:**
```html
<img src="http://localhost:9000/api/images/profile-1234567890.jpg" alt="Profile" />
```

## Project Structure

```
graphql-apollo/
├── app.js                      # Apollo Server setup
├── config.env                  # Environment variables
├── graphql/
│   ├── schema.js               # GraphQL type definitions
│   ├── resolvers.js            # Query & Mutation resolvers
│   └── test_db.js              # Database test utilities
├── db/
│   ├── connect_db.js           # MongoDB connection
│   └── connect_mysql.js        # MySQL connection
├── models/
│   └── user.js                 # Mongoose User model
├── controllers/
│   ├── user.js                 # User business logic
│   └── content.js              # Quran content logic
├── utils/
│   ├── save_image.js           # Image upload handler
│   └── sequelize.js            # Sequelize configuration
├── uploads/
│   └── profile_images/         # Uploaded images directory
├── routes/
│   └── user.js                 # Fallback REST routes
├── package.json
└── README.md
```

## Apollo Server 4 Setup

```javascript
const { ApolloServer } = require('@apollo/server');
const { expressMiddleware } = require('@apollo/server/express4');
const { ApolloServerPluginDrainHttpServer } = require('@apollo/server/plugin/drainHttpServer');
const http = require('http');

// Create HTTP server
const httpServer = http.createServer(app);

// Create Apollo Server
const server = new ApolloServer({
  typeDefs,
  resolvers,
  csrfPrevention: false,
  introspection: process.env.NODE_ENV !== 'production',
  plugins: [
    ApolloServerPluginDrainHttpServer({ httpServer })
  ]
});

// Start server
await server.start();

// Apply middleware
app.use(
  '/graphql',
  cors(),
  express.json(),
  expressMiddleware(server, {
    context: async ({ req }) => ({
      token: req.headers.authorization || '',
      user: req.user
    })
  })
);

// Start HTTP server
await new Promise(resolve => httpServer.listen({ port: 9000 }, resolve));
```

## Dual Database Support

### MongoDB (via Mongoose)
```javascript
// Primary database for user authentication
const User = require('./models/user'); // Mongoose model

const resolvers = {
  Query: {
    users: async () => await User.find()
  },
  Mutation: {
    register: async (_, { email, username, password }) => {
      const user = await User.create({ email, username, password });
      return { user, token };
    }
  }
};
```

### MySQL (via Sequelize)
```javascript
// Alternative/additional database
const { User: SequelizeUser } = require('./utils/sequelize');

const resolvers = {
  Query: {
    sqlUsers: async () => await SequelizeUser.findAll()
  }
};
```

## Frontend Integration (Redux + Apollo Client)

### Apollo Client Setup
```javascript
// frontend/apollo/src/index.js
import { ApolloClient, InMemoryCache, ApolloProvider } from '@apollo/client';
import { createUploadLink } from 'apollo-upload-client';

const uploadLink = createUploadLink({
  uri: 'http://localhost:9000/graphql',
  headers: {
    'apollo-require-preflight': 'true'
  }
});

const client = new ApolloClient({
  link: uploadLink,
  cache: new InMemoryCache()
});

function App() {
  return (
    <ApolloProvider client={client}>
      {/* Your app */}
    </ApolloProvider>
  );
}
```

### Redux Integration
```javascript
// frontend/apollo/src/store.js
import { configureStore } from '@reduxjs/toolkit';
import authReducer from './slices/authSlice';

export const store = configureStore({
  reducer: {
    auth: authReducer
  }
});
```

### Using Apollo Client with Redux
```javascript
import { useQuery, useMutation } from '@apollo/client';
import { useDispatch } from 'react-redux';
import { setUser } from './slices/authSlice';

const LOGIN = gql`
  mutation Login($username: String!, $password: String!) {
    login(username: $username, password: $password) {
      token
      user {
        id
        username
        email
      }
    }
  }
`;

function LoginForm() {
  const dispatch = useDispatch();
  const [login, { loading, error }] = useMutation(LOGIN);

  const handleSubmit = async (username, password) => {
    const { data } = await login({ variables: { username, password } });

    // Save to Redux
    dispatch(setUser(data.login.user));

    // Save token
    localStorage.setItem('token', data.login.token);
  };

  // ...
}
```

## Apollo Server Features

### 1. Error Handling
```javascript
const resolvers = {
  Mutation: {
    login: async (_, { username, password }) => {
      const user = await User.findOne({ username });

      if (!user) {
        throw new GraphQLError('User not found', {
          extensions: {
            code: 'USER_NOT_FOUND',
            http: { status: 404 }
          }
        });
      }

      // ...
    }
  }
};
```

### 2. Context (Authentication)
```javascript
app.use(
  '/graphql',
  expressMiddleware(server, {
    context: async ({ req }) => {
      const token = req.headers.authorization?.replace('Bearer ', '');

      if (token) {
        try {
          const decoded = jwt.verify(token, process.env.JWT_SECRET);
          const user = await User.findById(decoded.id);
          return { user };
        } catch (error) {
          return {};
        }
      }

      return {};
    }
  })
);
```

### 3. Protected Resolvers
```javascript
const resolvers = {
  Query: {
    users: async (_, __, context) => {
      if (!context.user) {
        throw new GraphQLError('Not authenticated', {
          extensions: { code: 'UNAUTHENTICATED' }
        });
      }

      return await User.find();
    }
  }
};
```

## Comparison with express-graphql

| Feature | Apollo Server (This) | express-graphql |
|---------|---------------------|-----------------|
| **File Uploads** | ✅ Built-in | ❌ Not supported |
| **Playground** | Apollo Studio | GraphiQL |
| **Subscriptions** | ✅ Built-in | Manual setup |
| **Caching** | ✅ Advanced | None |
| **Error Handling** | Advanced | Basic |
| **Plugins** | Extensive | Limited |
| **Performance Monitoring** | Apollo Studio | None |
| **Federation** | ✅ Supported | No |
| **Batch Queries** | ✅ Supported | Manual |
| **Production Ready** | ✅ Yes | Prototypes only |

## Production Best Practices

### 1. Disable Introspection in Production
```javascript
const server = new ApolloServer({
  typeDefs,
  resolvers,
  introspection: process.env.NODE_ENV !== 'production'
});
```

### 2. Enable CSRF Protection
```javascript
const server = new ApolloServer({
  typeDefs,
  resolvers,
  csrfPrevention: true // Enable in production
});
```

### 3. Rate Limiting
```javascript
const { ApolloServerPluginLandingPageDisabled } = require('@apollo/server/plugin/disabled');

const server = new ApolloServer({
  plugins: [
    process.env.NODE_ENV === 'production'
      ? ApolloServerPluginLandingPageDisabled()
      : ApolloServerPluginLandingPageLocalDefault()
  ]
});
```

### 4. Query Complexity Limiting
```javascript
// Prevent expensive queries
const depthLimit = require('graphql-depth-limit');

const server = new ApolloServer({
  validationRules: [depthLimit(5)]
});
```

## Performance Optimization

### 1. DataLoader (N+1 Problem)
```javascript
const DataLoader = require('dataloader');

const userLoader = new DataLoader(async (userIds) => {
  const users = await User.find({ _id: { $in: userIds } });
  return userIds.map(id => users.find(user => user.id === id));
});

const context = () => ({
  loaders: {
    user: userLoader
  }
});
```

### 2. Query Batching
Apollo Client automatically batches queries sent within 10ms.

### 3. Caching
```javascript
// Apollo Client cache
const cache = new InMemoryCache({
  typePolicies: {
    User: {
      keyFields: ['id']
    }
  }
});
```

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `PORT` | Server port | 9000 |
| `MONGO_URI` | MongoDB connection string | - |
| `DB_HOST` | MySQL host | localhost |
| `DB_USER` | MySQL username | root |
| `DB_PASSWORD` | MySQL password | - |
| `DB_NAME` | MySQL database name | quran_app_apollo |
| `JWT_SECRET` | JWT secret key | - |
| `NODE_ENV` | Environment | development |

## Advanced Features Showcase

This implementation demonstrates:

1. **File Uploads**: Profile image upload via GraphQL
2. **Dual Databases**: MongoDB + MySQL in same API
3. **Multiple ORMs**: Mongoose + Sequelize
4. **Static Serving**: Image serving endpoint
5. **Redux Integration**: Frontend state management
6. **Apollo Client**: Advanced GraphQL client features
7. **Production Config**: CSRF, introspection, error handling

## When to Use Apollo Server

**Choose Apollo Server When:**
- Building production GraphQL APIs
- Need file upload support
- Want subscriptions (real-time)
- Require advanced caching
- Need performance monitoring (Apollo Studio)
- Building GraphQL federation
- Want extensive plugin ecosystem

## Next Steps

- **Add Subscriptions**: Real-time updates with WebSocket
- **Implement DataLoader**: Solve N+1 problem
- **Add Tests**: Jest + GraphQL testing
- **Deploy**: Heroku, AWS, or Vercel
- **Add Federation**: Microservices with GraphQL

## Resources

- [Apollo Server Docs](https://www.apollographql.com/docs/apollo-server/)
- [Apollo Client Docs](https://www.apollographql.com/docs/react/)
- [GraphQL Upload](https://github.com/jaydenseric/graphql-upload)

## License

MIT
