# Quran App Monorepo

> A comprehensive learning project showcasing the same Quran application built with multiple backend architectures and technologies.

## Overview

This monorepo demonstrates my learning journey across different backend technologies, API architectures, and database management approaches. Each implementation provides the same core functionality while exploring different technical solutions.

## What This Project Showcases

- **API Architecture Patterns**: REST API vs GraphQL vs Apollo GraphQL
- **Database Technologies**: MongoDB (NoSQL) vs MySQL (SQL)
- **ORM & Query Builders**: Mongoose vs Sequelize vs raw SQL
- **GraphQL Implementations**: express-graphql vs Apollo Server
- **State Management**: Basic React state vs Redux Toolkit
- **File Upload Handling**: GraphQL multipart uploads with Apollo
- **Authentication**: JWT-based authentication across all implementations

## Project Structure

```
quran-app-monorepo/
├── backends/
│   ├── rest-mongodb/          # REST API with MongoDB & Mongoose
│   ├── rest-mysql/            # REST API with MySQL (raw SQL)
│   ├── rest-sequelize/        # REST API with Sequelize ORM
│   ├── graphql-express/       # GraphQL with express-graphql
│   └── graphql-apollo/        # Apollo GraphQL with file uploads
│
├── frontend/
│   ├── basic/                 # Standard React app (REST APIs)
│   └── apollo/                # React + Apollo Client + Redux
│
├── shared/                    # Shared utilities and types
├── docs/                      # Additional documentation
└── package.json              # Workspace configuration
```

## Technology Stack

### Backend Technologies
- **Node.js** - Runtime environment
- **Express.js** - Web framework (all implementations)
- **MongoDB** - NoSQL database
- **MySQL** - Relational database
- **Mongoose** - MongoDB ODM
- **Sequelize** - SQL ORM
- **GraphQL** - Query language
- **Apollo Server** - GraphQL server implementation
- **JWT** - Authentication

### Frontend Technologies
- **React 18** - UI library
- **React Router v6** - Routing
- **Redux Toolkit** - State management (Apollo version)
- **Apollo Client** - GraphQL client (Apollo version)
- **Bootstrap & MDB React** - UI components
- **Axios** - HTTP client (REST versions)

## Quick Start

### Prerequisites
- Node.js >= 14.0.0
- npm >= 7.0.0
- MongoDB (for MongoDB implementations)
- MySQL (for MySQL implementations)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/quran-app-monorepo.git
cd quran-app-monorepo
```

2. Install all dependencies:
```bash
npm run install:all
```

3. Set up environment variables for each backend (see individual backend READMEs)

### Running Individual Implementations

**REST API with MongoDB:**
```bash
npm run dev:rest-mongodb
# Runs on http://localhost:8000
```

**REST API with MySQL:**
```bash
npm run dev:rest-mysql
# Runs on http://localhost:8000
```

**REST API with Sequelize:**
```bash
npm run dev:rest-sequelize
# Runs on http://localhost:8000
```

**GraphQL with express-graphql:**
```bash
npm run dev:graphql-express
# Runs on http://localhost:5000
# GraphQL endpoint: http://localhost:5000/graphql
```

**Apollo GraphQL:**
```bash
npm run dev:graphql-apollo
# Runs on http://localhost:9000
# GraphQL endpoint: http://localhost:9000/graphql
```

**Frontend (Basic):**
```bash
npm run dev:frontend-basic
# Runs on http://localhost:3000
```

**Frontend (Apollo):**
```bash
npm run dev:frontend-apollo
# Runs on http://localhost:3000
```

## Backend Implementations Comparison

| Feature | REST MongoDB | REST MySQL | REST Sequelize | GraphQL Express | Apollo GraphQL |
|---------|--------------|------------|----------------|-----------------|----------------|
| **API Type** | REST | REST | REST | GraphQL | GraphQL |
| **Port** | 8000 | 8000 | 8000 | 5000 | 9000 |
| **Database** | MongoDB | MySQL | MySQL | MongoDB | MongoDB + MySQL |
| **ORM/ODM** | Mongoose | None (raw SQL) | Sequelize | Mongoose | Mongoose + Sequelize |
| **File Upload** | ✗ | ✗ | ✗ | ✗ | ✓ (10MB limit) |
| **GraphQL Server** | N/A | N/A | N/A | express-graphql | Apollo Server 4 |
| **State Mgmt** | Basic | Basic | Basic | Basic | Redux Toolkit |
| **Production Ready** | ✓ | ✓ | ✓ | ✓ | ✓✓ |
| **Complexity** | Medium | Medium | Medium | Medium | High |

## Core Features

All implementations provide:

- **User Authentication**: Register, login with JWT tokens
- **User Management**: Create, read, update, delete users
- **Quran Data**: Fetch Surahs (chapters) and verses
- **External API Integration**: Integration with Quran.com API
- **CORS Support**: Cross-origin requests enabled
- **Error Handling**: Comprehensive error responses

### Additional Features in Apollo Implementation:
- **File Uploads**: Profile image upload (GraphQL multipart)
- **Image Serving**: Static image serving endpoint
- **Redux State**: Centralized state management
- **Apollo Client**: Optimistic UI updates, caching

## API Endpoints

### REST APIs (MongoDB, MySQL, Sequelize)

```
POST   /login                 - User login
POST   /register              - User registration
GET    /get-surahs            - Fetch all Surahs
POST   /get-surahs/surah-info - Fetch specific Surah verses
GET    /get-users             - Get all users (authenticated)
PATCH  /update-user           - Update user info
DELETE /delete-user/:id       - Delete user
```

### GraphQL APIs (Express GraphQL, Apollo)

```graphql
# Queries
query {
  users                        # Get all users
  user(id: ID!)               # Get specific user
  getSurahs                   # Fetch all Surahs
  getSurahVerses(number: Int!) # Fetch Surah verses
}

# Mutations
mutation {
  register(email, username, password)
  login(username, password)
  updateUser(id, email, username)
  deleteUser(id)

  # Apollo only:
  uploadProfileImage(file: Upload!)
}
```

## Learning Outcomes

### REST vs GraphQL
- **REST**: Simple, cacheable, widely understood
- **GraphQL**: Flexible queries, no over-fetching, strong typing
- **Trade-offs**: REST simplicity vs GraphQL flexibility

### MongoDB vs MySQL
- **MongoDB**: Flexible schema, quick iteration, document-based
- **MySQL**: ACID compliance, relational integrity, structured data
- **When to use**: Unstructured data (MongoDB) vs structured/relational (MySQL)

### Raw SQL vs ORM
- **Raw SQL**: Full control, optimized queries, steeper learning curve
- **ORMs (Mongoose/Sequelize)**: Faster development, type safety, abstraction
- **Best practice**: Use ORMs for most cases, raw SQL for complex queries

### express-graphql vs Apollo Server
- **express-graphql**: Lightweight, simple setup, minimal features
- **Apollo Server**: Production-ready, advanced features (uploads, subscriptions, federation)
- **Recommendation**: Apollo for production, express-graphql for learning

## Project Evolution

This project evolved through the following stages:

1. **REST + MongoDB** - Initial implementation with NoSQL
2. **GraphQL Exploration** - Learning GraphQL with express-graphql
3. **MySQL Integration** - Exploring relational databases
4. **Sequelize ORM** - Professional database abstraction
5. **Apollo Production** - Production-grade GraphQL with advanced features

Each stage built upon learnings from the previous, demonstrating real-world technology adoption patterns.

## Documentation

- [Comparison Guide](./COMPARISON.md) - Detailed comparison of all implementations
- [Architecture Overview](./docs/architecture.md) - System architecture documentation
- [API Comparison](./docs/api-comparison.md) - API design patterns

## Individual Backend Docs

- [REST MongoDB README](./backends/rest-mongodb/README.md)
- [REST MySQL README](./backends/rest-mysql/README.md)
- [REST Sequelize README](./backends/rest-sequelize/README.md)
- [GraphQL Express README](./backends/graphql-express/README.md)
- [Apollo GraphQL README](./backends/graphql-apollo/README.md)

## Future Enhancements

Potential additions to expand this learning project:

- [ ] Docker containerization for all implementations
- [ ] GraphQL subscriptions (real-time updates)
- [ ] Microservices architecture version
- [ ] PostgreSQL implementation
- [ ] TypeScript migration
- [ ] Testing suite (Jest, Supertest, GraphQL Testing)
- [ ] CI/CD pipeline
- [ ] Caching layer (Redis)
- [ ] API rate limiting
- [ ] GraphQL federation

## Contributing

This is a personal learning project, but suggestions and feedback are welcome! Feel free to:
- Open issues for discussion
- Suggest improvements
- Share alternative approaches

## License

MIT License - Feel free to use this project for learning purposes.

## Acknowledgments

- Quran data provided by [Quran.com API](https://quran.com)
- Inspired by the need to understand different backend architectures
- Built as a comprehensive learning and portfolio project

---

**Note**: This is a learning and demonstration project. Each implementation showcases different technologies and approaches to solving the same problem. The goal is educational rather than production deployment.
