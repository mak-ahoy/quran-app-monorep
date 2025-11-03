# REST API with Sequelize ORM

A RESTful API implementation using Express.js with Sequelize ORM for MySQL.

## Overview

This implementation demonstrates modern ORM usage with Sequelize, providing a balance between raw SQL control and developer productivity. Sequelize offers database abstraction, migrations, validations, and works with multiple SQL databases.

## Tech Stack

- **Runtime**: Node.js
- **Framework**: Express.js 4.19.2
- **Database**: MySQL
- **ORM**: Sequelize 6.37.3
- **MySQL Driver**: mysql2 3.10.2
- **Authentication**: JWT (jsonwebtoken 9.0.2)
- **Password Hashing**: bcrypt 5.1.1

## Features

- Sequelize ORM for database operations
- Model-based data access
- Automatic schema synchronization
- Built-in validations
- Migration support
- Association/relationship management
- Query builder interface
- Transaction support

## Installation

```bash
# From monorepo root
npm install --workspace=backends/rest-sequelize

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
DB_NAME=quran_app_sequelize
JWT_SECRET=your_jwt_secret_key
NODE_ENV=development
```

## Database Setup

1. Install MySQL

2. Create the database:
```sql
CREATE DATABASE quran_app_sequelize;
```

3. Sequelize will auto-create tables on first run via `sync()`

## Running the Server

```bash
# Development mode
npm run dev:rest-sequelize

# Production mode
npm start
```

Server runs on `http://localhost:8000`

## Sequelize Setup

### Connection Configuration
```javascript
// sequelize.js
const { Sequelize } = require('sequelize');

const sequelize = new Sequelize(
    process.env.DB_NAME,
    process.env.DB_USER,
    process.env.DB_PASSWORD,
    {
        host: process.env.DB_HOST,
        dialect: 'mysql',
        logging: false, // Set to console.log to see SQL queries
        pool: {
            max: 5,
            min: 0,
            acquire: 30000,
            idle: 10000
        }
    }
);

module.exports = sequelize;
```

### Model Definition
```javascript
// models/user.js
const { DataTypes } = require('sequelize');
const sequelize = require('../sequelize');

const User = sequelize.define('User', {
    id: {
        type: DataTypes.INTEGER,
        autoIncrement: true,
        primaryKey: true
    },
    email: {
        type: DataTypes.STRING,
        allowNull: false,
        validate: {
            isEmail: true
        }
    },
    username: {
        type: DataTypes.STRING,
        allowNull: false,
        unique: true,
        validate: {
            len: [3, 50]
        }
    },
    password: {
        type: DataTypes.STRING,
        allowNull: false
    }
}, {
    tableName: 'users',
    timestamps: true // Adds createdAt and updatedAt
});

module.exports = User;
```

### Database Sync
```javascript
// app.js
sequelize.sync({ alter: true })
    .then(() => console.log('Database synced'))
    .catch(err => console.error('Sync error:', err));
```

## Sequelize Query Examples

### Create User
```javascript
const user = await User.create({
    email: 'user@example.com',
    username: 'johndoe',
    password: hashedPassword
});
```

### Find User
```javascript
// Find by primary key
const user = await User.findByPk(id);

// Find one with conditions
const user = await User.findOne({
    where: { username: 'johndoe' }
});
```

### Get All Users
```javascript
const users = await User.findAll({
    attributes: ['id', 'email', 'username'], // Select specific fields
    order: [['createdAt', 'DESC']] // Order by creation date
});
```

### Update User
```javascript
await User.update(
    { email, username },
    { where: { id } }
);

// Or update instance
const user = await User.findByPk(id);
user.email = newEmail;
await user.save();
```

### Delete User
```javascript
await User.destroy({
    where: { id }
});
```

## Advanced Sequelize Features

### Validations
```javascript
const User = sequelize.define('User', {
    email: {
        type: DataTypes.STRING,
        validate: {
            isEmail: true,
            notEmpty: true
        }
    },
    username: {
        type: DataTypes.STRING,
        validate: {
            len: [3, 50],
            isAlphanumeric: true
        }
    },
    age: {
        type: DataTypes.INTEGER,
        validate: {
            min: 13,
            max: 120
        }
    }
});
```

### Associations
```javascript
// One-to-Many
User.hasMany(Post);
Post.belongsTo(User);

// Many-to-Many
User.belongsToMany(Role, { through: 'UserRoles' });
Role.belongsToMany(User, { through: 'UserRoles' });

// Query with associations
const users = await User.findAll({
    include: [Post]
});
```

### Transactions
```javascript
const t = await sequelize.transaction();

try {
    const user = await User.create({ ... }, { transaction: t });
    const profile = await Profile.create({ userId: user.id }, { transaction: t });

    await t.commit();
} catch (error) {
    await t.rollback();
    throw error;
}
```

### Raw Queries
```javascript
const [results, metadata] = await sequelize.query(
    'SELECT * FROM users WHERE username = ?',
    {
        replacements: ['johndoe'],
        type: QueryTypes.SELECT
    }
);
```

## Migrations

### Create Migration
```bash
npx sequelize-cli migration:generate --name add-phone-to-users
```

### Migration File Example
```javascript
// migrations/20240101-add-phone-to-users.js
module.exports = {
    up: async (queryInterface, Sequelize) => {
        await queryInterface.addColumn('users', 'phone', {
            type: Sequelize.STRING,
            allowNull: true
        });
    },

    down: async (queryInterface, Sequelize) => {
        await queryInterface.removeColumn('users', 'phone');
    }
};
```

### Run Migrations
```bash
npx sequelize-cli db:migrate
npx sequelize-cli db:migrate:undo # Rollback last migration
```

## Project Structure

```
rest-sequelize/
├── app.js                  # Main Express application
├── sequelize.js            # Sequelize instance
├── config.env              # Environment variables
├── db/
│   └── connect_sequelize.js # Database connection
├── models/
│   └── user.js             # Sequelize User model
├── controllers/
│   ├── user.js             # User operations with Sequelize
│   └── content.js          # Quran content logic
├── routes/
│   └── user.js             # Route definitions
├── migrations/             # Database migrations (optional)
├── seeders/                # Seed data (optional)
├── package.json
└── README.md
```

## Comparison with Other SQL Implementations

| Feature | Sequelize (This) | Raw MySQL |
|---------|------------------|-----------|
| **Query Syntax** | JavaScript methods | SQL strings |
| **Type Safety** | Model-based | Manual |
| **Migrations** | Built-in CLI | Manual scripts |
| **Validations** | Built-in | Manual |
| **Associations** | Automatic | Manual JOINs |
| **Database Support** | MySQL, PostgreSQL, SQLite, MSSQL | MySQL only |
| **Learning Curve** | Moderate | SQL knowledge required |
| **Performance** | Slight overhead | Optimal |
| **Productivity** | High | Medium |

## Sequelize vs Mongoose

| Aspect | Sequelize (SQL) | Mongoose (NoSQL) |
|--------|-----------------|------------------|
| **Database** | Relational (MySQL, PostgreSQL) | Document (MongoDB) |
| **Schema** | Strict | Flexible |
| **Syntax** | Similar API | Similar API |
| **Joins** | Native associations | Population/$lookup |
| **Migrations** | Required | Optional |
| **Validation** | Both have built-in validations | Both have built-in validations |

## Benefits of Sequelize

✅ **Database Agnostic**: Switch between MySQL, PostgreSQL, SQLite
✅ **Migrations**: Version control for database schema
✅ **Type Safety**: Models define data structure
✅ **Productivity**: Less boilerplate than raw SQL
✅ **Validations**: Built-in data validation
✅ **Associations**: Easy relationship management
✅ **Active Community**: Well-maintained, popular ORM

## Drawbacks

❌ **Learning Curve**: Need to learn Sequelize API
❌ **Abstraction**: May hide underlying SQL
❌ **Performance**: Slight overhead vs raw SQL
❌ **Complex Queries**: Sometimes raw SQL is easier

## Production Best Practices

1. **Use Migrations**: Don't use `sync()` in production
   ```javascript
   if (process.env.NODE_ENV !== 'production') {
       sequelize.sync({ alter: true });
   }
   ```

2. **Connection Pooling**: Configure pool size
   ```javascript
   pool: {
       max: 10,
       min: 2,
       acquire: 30000,
       idle: 10000
   }
   ```

3. **Logging**: Disable in production, enable in development
   ```javascript
   logging: process.env.NODE_ENV === 'development' ? console.log : false
   ```

4. **Indexes**: Add indexes for frequently queried fields
   ```javascript
   username: {
       type: DataTypes.STRING,
       unique: true,
       index: true
   }
   ```

## Environment Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `PORT` | Server port | 8000 |
| `DB_HOST` | MySQL host | localhost |
| `DB_USER` | MySQL username | root |
| `DB_PASSWORD` | MySQL password | password123 |
| `DB_NAME` | Database name | quran_app_sequelize |
| `JWT_SECRET` | JWT secret key | your_secret |
| `NODE_ENV` | Environment | development/production |

## Common Sequelize Methods

```javascript
// Create
Model.create(data)
Model.bulkCreate([data1, data2])

// Read
Model.findAll()
Model.findByPk(id)
Model.findOne({ where })
Model.count({ where })

// Update
Model.update(data, { where })
instance.save()

// Delete
Model.destroy({ where })
instance.destroy()

// Aggregation
Model.sum('field', { where })
Model.max('field')
Model.min('field')
```

## When to Use Sequelize

**Choose Sequelize When:**
- Building production REST APIs with SQL
- Need database abstraction and portability
- Want built-in migrations and validations
- Team prefers ORM over raw SQL
- Rapid development is important

**Choose Raw SQL When:**
- Performance is critical
- Complex, optimized queries needed
- You're very comfortable with SQL
- Working with existing SQL codebase

## Next Steps

- **Explore Associations**: Add Posts, Comments models with relationships
- **Try GraphQL**: See `backends/graphql-apollo` which uses Sequelize with GraphQL
- **Add Testing**: Write tests for models and controllers
- **Implement Caching**: Add Redis for query caching

## License

MIT
