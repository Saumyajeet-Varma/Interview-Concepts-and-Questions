# **Database**

A Database is an organised collection of data that is stored electronically so that it can be easily accessed, managed, retrieved, updated, and deleted.  
In simple words, a database is a place where we store information in a structured way so that we can whenever required.

# **Why do we need a Database ?**

* Storing large amount of information
* Searching for specific information
* Updating existing information
* Managing multiple users accessing data simultaneously
* Maintaining data consistency and security
* Recovering information when something goes wrong

# **Database in Backend Context**

In backend development, a database is a persistent storage system where your backend application stores and retrieves application data.

### Why does a backend need a database ?

Consider a scenario where we store data in application memory (RAM)  
Then

* If the server restarts, the array becomes empty
* If the server crashes, the data is lost
* If multiple backend instances are running, each has its own array
* As the application grows, storing everything in memory becomes impractical

We need persistent storage, which is why we use databases.

### RAM vs Disk

Computers have different types of storage. 2 important ones are:

* RAM (Random Access Memory)
* Disk storage (SSD/HDD)

| Property | RAM | Disk |
| :---- | :---- | :---- |
| **Speed** | Very fast | Slower |
| **Cost per GB** | Expensive | Cheaper |
| **Persistence** | Volatile | Persistent |
| **Data after restart** | Lost | Retained |
| **Capacity** | Usually lower | Usually higher |
| **Primary purpose** | Active working data | Long-term storage |

Backend applications use disk storage, but disk and RAM serve different purposes. We don’t generally treat disk as RAM because their performance and characteristics are different

### Caching and Redis

Caching is the process of storing frequently accessed data in a faster storage layer so that future requests can retrieve it quickly. This reduces repeated database queries and improves response times.

Redis is an in-memory data store commonly used as a caching layer in backend applications.  
RAM is faster but expensive than disk, hence Redis primarily stores and serves data from RAM. This makes it extremely fast for retrieving frequently accessed data.

# **DBMS**

A DBMS (Database Management System) is software that acts as an interface between users/applications and database. It allows us to create, store, retrieve, update, delete and manage data efficiently.

In backend development, our application generally doesn’t interact directly with database files on disk. It communicates with a DBMS, which manages how data is stored and accessed.

### Responsibility of DBMS

* Data storage and retrieval
    * Stores data in an organised manner
    * Retrieves requested information
    * Supports insertion, deletion and modification
* Data security and authorization
* Data integrity
* Concurrency control
    * Multiple users can access the same database simultaneously. A DBMS manages concurrent operations to prevent problems such as lost update and inconsistent data.
* Transaction management
    * A DBMS manages transactions using ACID properties:
        * **Atomicity:** All operations happen or non happen
        * **Consistency:** Data remains valid
        * **Isolation:** Concurrent transactions don’t interfere incorrectly
        * **Durability:** Committed data survives failures
* Backup and recovery
    * A DBMS provides mechanisms to recover data after:
        * Server crashes
        * Power failures
        * Accidental data deletion
        * Hardware failures

### Advantages of DBMS over traditional file systems

**Parsing and Querying**  
Parsing means analysing an input to understand its structure, syntax and meaning.  
In a database system, when we write an SQL query, the DBMS processes the query through several stages:

* **Parsing:** Checks whether the SQL syntax is valid
* **Semantic analysis:** Checks whether the table and column names exist and whether the query makes sense
* **Query optimization:** Determines an efficient execution plan
* **Execution:** Executes the plan and retrieves the result

What happens in text files ? If data is stored in .txt file, our application must implement its own logic to:

* Open the file
* Read its content
* Split each line
* Parse individual values
* Convert strings into appropriate data types
* Search for the required record

**Structure and Organization**  
A DBMS provides a defined structure or schema for organizing data.  
The DBMS enforces the constraints which are defined like (defined by user):

* `id` must be unique
* `name` cannot be NULL
* `email` must be unique

Your application must validate the data itself, a DBMS provides schemas, data types, and constraints to enforce data correctness.

**Concurrency**  
This is one of the biggest advantages of DBMS.  
Imagine an application with 1000 users, all of them are accessing and modifying data simultaneously. A DBMS provides concurrency control to manage these operations safely.  
It avoids the problem of the Lost update.  
A DBMS uses mechanisms such as locks, transaction isolation, and concurrency control to prevent such anomalies.

**Other Advantages:**

* Data searching
* Data validation
* Security
* Relationships
* Transactions
* Backup and Recovery

# **Types of DBMS**

### Relational DBMS (RDBMS)

A Relational DBMS (RDBMS) stores data in the form of tables consisting of rows and columns.  
The word relational comes from the relationships that can be established between different tables.

**Characteristics of RDBMS**

* Fixed schema
* Relationships
* SQL support
* ACID transactions
* Normalization

**Examples of RDBMS**

* PostgreSQL
* MySQL
* Oracle Database
* Microsoft SQL Server

### Non-relational DBMS

A Non-Relational DBMS stores data without requiring the traditional relational table structure.  
It uses Collections and Documents.  
Unlike RDBMS, NoSQL databases support multiple models.

**Characteristics of Non-Relational DBMS**

* Flexible schema
* Different data models { Key-Value, Document, Column-Family, Graph }
* Horizontal scalability
* Denormalization
* Flexible data representation

**Examples of Non-Relational DBMS**

* Redis (Key-Value)
* MongoDB (Documents)
* Apache Cassandra (Column-Family)
* Neo4j (Graph)
* DynamoDB (Key-Value and Document)

### Relational vs Non-Relational DBMS

| Parameter | RDBMS | Non-Relational DBMS |
| :---- | :---- | :---- |
| **Data storage** | Tables | Documents, key-value, graphs, etc… |
| **Schema** | Generally predefined | Flexible |
| **Relationships** | Foreign keys and joins | Often embedded data or references |
| **Query language** | SQL | NoSQL |
| **Normalization** | Commonly used | Denormalization is common |
| **Scaling** | Vertical and horizontal | Horizontal |
| **Transactions** | ACID support | Varies by DB |
| **Data consistency** | Structured, relational data | Flexible or specialized data models |

# **Schema**

A schema is a blueprint or structure that defines how data should be organized and stored in a database  
It specifies things like:

* What fields a document or record can obtain
* What data types those fields should have
* Which fields are required or optional
* What validation rules should be applied
* How different pieces of data are related

### Schema Design

Schema design is the process of deciding how data should be structured, organized, stored, and related within a database  
A good schema design helps improve:

* Data consistency
* Query performance
* Data organization
* Maintainability
* Scalability

Schema Examples: [GitHub](https://github.com/Saumyajeet-Varma/Learn-Data-Modeling-Mongoose/tree/main/models)

### Types of Relationships

A relationship defines how two entities or collections are associated with each other  
There are 3 common types of relationships

* One-to-One (1:1)
* One-to-Many (1:N)
* Many-to-Many (N:N)

**One-to-One (1:1)**  
In a one-to-one relationship, one record in a collection is associated with exactly one record in another collection, and vice versa  
Example: User and UserProfile

**One-to-Many (1:N)**  
In a one-to-many relationship, one record in a collection is associated with multiple records in another collection  
Example: User and Orders

**Many-to-Many (N:N)**  
In a many-to-many relationship, multiple records in a collection is associated with multiple records in another collection  
Example: Students and Courses

# **DBMS Drivers**

A DBMS Driver is a software library that allows an application to communicate with a particular database management system  
Backend doesn’t automatically know how to communicate with PostgreSQL or MongoDB. It needs a driver that understands the database’s communication protocol  
The driver handles things such as:

* Establishing database connections
* Sending SQL queries
* Receiving query results
* Converting database values into application-friendly types
* Managing connection pooling

One of the popular PostgreSQL driver is pg

**Key takeaway:** A database driver provides the low-level communication between your application and the DBMS.

# **ORM**

ORM \- Object-Relational Mapping  
An ORM is a tool that allows developers to interact with relational databases using programming language objects and methods instead of writing SQL queries for every operation.  
It maps:

* Database tables → Models/Classes
* Database rows → Objects/Records
* Database columns → Object properties

The ORM translates these operations into database queries and communicates with the database through an appropriate driver or adapter.

### Read

Instead of writing:

```sql
SELECT * FROM users WHERE id = 101;
```

You can write:

```ts
const user = await prisma.user.findUnique({
	where: {
		id: 101
}
});
```

### Write

Instead of writing:

```sql
INSERT INTO users (name, email)
VALUES ('Saumyajeet', 'samm@test.com');
```

You can write:

```ts
const user = await prisma.user.create({
	data: {
		name: "Saumyajeet",
		email: "samm@test.com"
}
});
```

### Architecture of ORM

Application ⟷ ORM ⟷ Database Driver / Adapter ⟷ PostgreSQL

### Advantages of ORM

* Reduces repetitive SQL code
* Provides a convenient programming interface
* Supports relationships between models
* Often provides type safely and autocomplete
* Helps manage database migrations
* Makes manage CRUD operations easier

### Disadvantages of ORM

* Complex queries may be harder to express
* Generated SQL might not always be optimal
* Additional abstraction can introduce overhead
* Developers still need to understand SQL and database internals

# **ODM**

ODM \- Object-Document Mapping  
An ODM is similar to an ORM, but instead of mapping objects to relational database tables, it maps application objects to documents in a document database.  
However, an ODM provides an additional abstraction through models, schemas, validation, and convenient methods

### Read

Instead of writing MongoDB query:

```js
db.users.finOne({
_id: 101
})
```

You can write:

```js
const user = await User.findOne({
	_id: 101
});
```

### Write

Instead of writing:

```js
db.users.insertOne({
    name: "Saumyajeet",
    email: "samm@test.com"
});
```

You can write:

```js
const user = await User.create({
    name: "Saumyajeet",
    email: "samm@test.com"
});
```

### Architecture of ODM

Application ⟷ ODM ⟷ Database Driver / Adapter ⟷ MongoDB

### Advantages of ODM

* Reduces repetitive SQL code
* Provides a convenient programming interface
* Supports schema definition and data validation
* Provides middleware and hooks for database operations
* Supports relationship between documents using references and population
* Makes manage CRUD operations easier
* Improves code organization through models
* Supports type casting and default values

### Disadvantages of ODM

* Complex queries may be harder to express
* Additional abstraction can introduce performance overhead
* Developers may have less direct control over database operations
* Developers still need to MongoDB and document database concepts
* ODM schemas may add unnecessary restrictions when working with highly flexible document structures

# **Database Migration**

Database Migration is the process of managing changes to a database’s structure and sometimes its data over time.

**Why do we need migration ?**  
Imagine your application is running in production and has thousands of users. You cannot simply delete your database and recreate it whenever you change your schema.  
Migrations allow you to:

* Add or remove columns
* Create or drop tables
* Modify data types
* Add indexes and constraints
* Rename columns
* Modify existing data when necessary

**Important:** Migration history helps keep database schema changes consistent across development, testing, and production environments.

### Migration file

A migration file is a file containing the database changes that need to be applied.  
Suppose you want to add a `phone` column to your users table  
A migration file might contain:

```sql
ALTER TABLE users
ADD COLUMN phone VARCHAR(15);
```

Migration tools usually maintain a directory containing migration files

```md
prisma/
│
├── schema.prisma
│
└── migrations/
    │
    ├── 20261213090000_init/
    │   └── migration.sql
    │
    ├── 20261213100000_add_phone/
    │   └── migration.sql
    │
    └── migration_lock.toml
```

Here:

* `init` creates the initial database structure
* `add_phone` adds the phone column
* Each migration has a unique identifier
* Migration history helps determine which changes have already been applied

### Migration history table

Migration tools maintain a table in the database to track applied migrations.  
In prisma, this table is called `_prisma_migrations`  
It tracks information such as:

* Migration name
* Migration start and completion times
* Whether the migration was applied successfully
* Migration checksum

### Up Migration

An up migration moves the database schema forward  
Applies changes to Database

```sql
ALTER TABLE users
ADD COLUMN phone VARCHAR(15);
```

### Down Migration

A down migration reverses the changes  
Reverses a previously applied change

```sql
ALTER TABLE users
DROP COLUMN phone;
```

### Data Migration

There is a slight difference between schema migration and data migration  
**Schema Migration:** Changes the structure of the database  
**Data Migration:** Changes or transforms the actual data stored in the database

Suppose your users table has `first_name` and `last_name`  
Now your application requires a single `full_name` column  
You need to:

1. Add the `full_name` column
2. Combine `first_name` and `last_name`
3. Populate the new column
4. Eventually remove the old columns if they are no longer needed

```sql
ALTER TABLE users
ADD COLUMN full_name VARCHAR(200);

UPDATE users
SET fullname = CONCAT(first_name, ' ', last_name);
```

### Database Seeding

Database seeding is a process of inserting predefined or initial data into a database.

When a new registers, you application may need predefined expense categories:

* Food
* Travel
* Shopping
* Rent
* Entertainment
* Utilities

Instead of manually inserting these categories every time, you can create a seed script

**Example without seeding**  
You manually execute:

```sql
INSERT INTO categories (name)
VALUES
    ('Food'),
    ('Travel'),
    ('Shopping'),
    ('Rent'),
    ('Entertainment');
```

**Example with seeding**  
Create a file:

```md
prisma/
    schema.prisma
    seed.ts
    migrations/
```

Inside `seed.ts`:

```ts
import { PrismaClient } from "../generated/prisma/client";

const prisma = new PrismaClient();

async function main() {
    const categories = [
        "Food",
        "Travel",
        "Shopping",
        "Rent",
        "Entertainment",
        "Utilities"
    ];

    for (const name of categories) {
        await prisma.category.upsert({
            where: {
                name
            },
            update: {},
            create: {
                name
            }
        });
    }

    console.log("Database seeded successfully!");
}

main()
    .catch((error) => {
        console.error(error);
        process.exit(1);
    })
    .finally(async () => {
        await prisma.$disconnect();
    });
```

**How to seed data using Prisma**  
Step 01: Install tsx

```bash
npm install -D tsx
```

Step 02: Configure prisma.config.ts

```ts
import "dotenv/config";
import { defineConfig, env } from "prisma/config";

export default defineConfig({
    schema: "prisma/schema.prisma",

    migrations: {
        path: "prisma/migrations",
        seed: "tsx prisma/seed.ts"
    },

    datasource: {
        url: env("DATABASE_URL")
    }
});
```

Step 03: Create seed.ts

```ts
import { PrismaClient } from "../generated/prisma/client";

const prisma = new PrismaClient();

async function main() {
    const categories = [
        "Food",
        "Travel",
        "Shopping",
        "Rent",
        "Entertainment",
        "Utilities"
    ];

    for (const name of categories) {
        await prisma.category.upsert({
            where: {
                name
            },
            update: {},
            create: {
                name
            }
        });
    }

    console.log("Database seeded successfully!");
}

main()
    .catch((error) => {
        console.error(error);
        process.exit(1);
    })
    .finally(async () => {
        await prisma.$disconnect();
    });
```

Step 04: Execute the seed script

```bash
npx prisma db seed
```

Prisma executes the command configured in `prisma.config.ts`

**Migration tools**

* Prisma Migrate
    * Works with Prisma ORM
    * Generates migration files from schema changes
    * Supports custom SQL migrations
    * Tracks migration history
* Flyway
    * SQL-based migration tool
    * Uses versioned migration files
    * Tracks applied migrations
    * Supports undo migrations in its Teams edition
* Liquibase
    * Uses changesets
    * Supports SQL, XML, TAML, and JSON changelogs
    * Supports rollback operations
    * Useful for enterprise database management

# **Advanced Database Features**

### Indexing

Indexing is a database optimization technique that helps retrieve records faster without scanning every row in a table.

**Without Indexing**  
Suppose your application has 1 million transactions

```sql
SELECT *
FROM transactions
WHERE user_id = 101;
```

If there is no index on `user_id`, PostgreSQL may perform a **Sequential Scan**.  
For a table with 1 million rows, the database may need to examine all 1 million rows.

**With Indexing**  
Now create an index

```sql
CREATE INDEX idx_transactions_user_id
ON transactions(user_id);
```

PostgreSQL creates an index structure that helps locate rows belonging to a particular user.  
Instead of scanning every row, the database can navigate the index to locate matching rows.

For a balanced B-tree index, lookup is approximately logarithmic in the number of indexed entries, although retrieving many matching rows still has a cost.

**How does an index work internally ?**  
Most commonly, PostgreSQL uses a **B-tree index** by default.  
A B-tree is a balanced search tree that organizes keys in sorted order.  
If you search for 75:

* Start at 50
* Since 75 is greater than 50, move right
* Find 75
* Follow the index entry to the corresponding table row.

This avoids checking every record.

**Types of Indexes**

| Index type | Purpose | Example                  |
| :---- | :---- |:-------------------------|
| B-tree | Equality, range, sorting | `age > 20`               |
| Hash | Equality comparisons | `user_id = 101`          |
| GIN | Multi-value and composite data | JSONB, arrays, full-text |
| GiST | Spatial and specialized searches | Geometrical data         |
| BRIN | Large tables with naturally correlated data | Time-series records      |

**Unique Index**  
Ensures that duplicate indexed values aren’t allowed.

```sql
CREATE UNIQUE INDEX idx_users_email
ON users(email);
```

**Note:** A UNIQUE constraint also creates a unique index in PostgreSQL automatically. You generally don't need to create another one separately.

**Composite Index**  
An index created on multiple columns.

```sql
CREATE INDEX idx_transactions_user_date
ON transactions(user_id, created_at);
```

Useful for queries like:

```sql
SELECT *
FROM transactions
WHERE user_id = 101
ORDER BY created_at DESC;
```

**Important:** Column order matters  
An index on (`user_id`, `created_at`) is specially useful for queries filtering by `user_id`, or by `user_id` and `created_at`

**Disadvantages of Indexing**

* They consume additional disk space
* INSERT operations become more expensive
* UPDATE operations may require index maintenance
* DELETE operations may require index maintenance
* Too many indexes can reduce write performance

**Remember:** Indexing improves read performance at the cost of additional storage and write overhead.

### Query Optimization

A DBMS doesn’t blindly execute the query exactly as written. It can analyze different execution strategies and choose an efficient one. This is called **Query Optimization**.

For example:

```sql
SELECT *
FROM transactions
WHERE user_id = 101;
```

The database might choose between:

* **Sequential Scan**: Read the table
* **Index Scan**: Use an index to locate records
* **Bitmap Index Scan**: Use an index to identify matching rows, then retrieve table pages efficiently.

In PostgreSQL, you can inspect the execute plan

```sql
EXECUTE ANALYZE
SELECT * 
FROM transactions
WHERE user_id = 101;
```

This shows information such as:

* Scan type
* Estimated cost
* Actual execution time
* Number of rows returned
* Number of rows examined

`EXECUTE ANALYZE` actually executes the query, so be careful when using it with queries that modify data.

### Database Partitioning

Partitioning is the process of dividing a large database table into smaller, manageable pieces called partitions  
Suppose we have an application that has 100 million transactions, searching through one massive table can become expensive. Instead we can divide transactions based on their creation date. E.g. `transaction_2024`, `transactions_2025`, `transactions_2026`.

**Types of partitioning**

* **Range partitioning:** Divides data based on ranges, such as dates or IDs.
* **List partitioning:** Divides data based on specific values, such as country or region.
* **Hash partitioning:** Distributes records using a hash function.

```sql
CREATE TABLE transactions (
	id BIGINT, 
	user_id BIGINT,
	amount DECIMAL(10, 2)
	created_at DATE
)
PARTITION BY RANGE (created_at);
```

```sql
CREATE TABLE transactions_2026
PARTITION OF transactions
FOR VALUES FROM ('2026-01-01')
TO ('2027-01-01');
```

**Benefit:** When querying 2026 transactions, PostgreSQL can skip partitions that don’t contain relevant dates. This is called partition pruning.  
**Important:** Partitioning is not automatically faster for every query. It is most useful when queries filter on the partition key and the table is sufficiently large.

### Replication

Replication means maintaining copies of database data on multiple database servers.  
Imagine your application uses one PostgreSQL server. If that server fails, your application might become unavailable. Replication helps improve availability and can distribute read workloads.

**Synchronous Replication**  
The primary waits for confirmation from designated replicas before reporting a successful commit.

* Stronger guarantees about replicated data.
* Can increase write latency

**Asynchronous Replication**  
The primary doesn’t wait for replicas to confirm every transaction.

* Lower write latency
* Replicas may temporarily lag behind the primary

**Benefits:**

* Improve availability
* Read scalability
* Disaster recovery support

**Important:** Replication is not the same as backup. If you accidentally delete data on primary, that deletion may also propagate to replicas.

### Sharding

Sharding means dividing a database into multiple independent database partitions or servers, where each server stores only one portion of overall data.  
This is a form of horizontal scaling.  
Suppose you have 100 million users. Instead of storing everything on one database server, you distribute users across multiple servers.

How is data distributed ?  
A common method is hash-based sharding

```ts
const shardNumber = userId % 3;
```

**Benefits:**

* Distributes workload
* Increase storage capacity
* Supports horizontal scaling

**Challenges:**

* Cross-hand queries are complicated
* Transactions across shards are difficult
* Rebalancing data can be complex.

| Replication | Sharding |
| :---- | :---- |
| Copies the same data | Divides data into different subsets |
| Improves availability | Improves horizontal scaling |
| Can distributes reads | Distributes storage and workload |
| Multiple copies | Different portions of data |

### Transactions

A transaction is a group of database operations treated as one logical unit

Consider transferring \$1000 from Account A to Account B, Two operations are required:

1. Deduct \$1000 from Account A
2. Add \$1000 to Account B

What happens if the first operation succeeds but the second fails ?  
Money would disappear \!\!\!  
We use transactions to ensure both operations success or neither takes effect.

```sql
BEGIN

UPDATE accounts
SET balance = balance - 1000
WHERE id = 1;

UPDATE accounts
SET balance = balance + 1000
WHERE id = 2;

COMMIT;
```

If something goes wrong, we can execute

```sql
ROLLBACK;
```

### ACID Theorem

ACID properties ensure that database transactions are executed reliably, even when errors, concurrent requests, or system failure

* A :: Atomicity
* C :: Consistency
* I :: Isolation
* D :: Durability

| Property | Explanation |
| :---- | :---- |
| Atomicity | All operations succeeds or none |
| Consistency | Constraints and invariants remain valid |
| Isolation | Concurrent transactions are controlled |
| Durability | Committed data survives failure |

### CAP Theorem

CAP theorem is a concept in Distributed Database Systems.  
It states that a distributed data system cannot simultaneously guarantee of the following properties when a network partition occurs

* C :: Consistency
* A :: Availability
* P :: Partition Tolerance

| Property | Explanation |
| :---- | :---- |
| Consistency | Every read receives the latest successful write or an error |
| Availability | Every request to a non-failing node receives a response, even if the data may be stale |
| Partition Tolerance | The system continues operating despite network communication failures between nodes |

### Concurrency Control and MVCC

We previously discussed concurrency, where multiple users access the database simultaneously.  
One important technique used by PostgreSQL is **MVCC (Multi-Version Concurrency Control)**.  
Instead of requiring every reader to wait for every writer, MVCC allows transactions to work with appropriate versions of rows.

For example:

* Transaction A reads an account balance.
* Transaction B updates that balance.
* Transaction A can continue reading a version consistent with its transaction snapshot.

**Key rules:**

* Each transaction gets a snapshot of committed data at its start time
* Transactions can only see row versions created by earlier, committed transactions
* Multiple versions of the same row can exist simultaneously
* No blocking; readers don't block writers, writers don’t block readers

**Benefits:**

* Reduces read-write blocking
* Improves concurrency
* Supports transaction isolation

### Views and Materialized Views

Both are used to simplify queries and present data in a reusable format

**View**  
A View is a virtual table created using a SQL query  
Suppose you frequently need user information along with their transactions. Instead of writing the same `JOIN` repeatedly:

```sql
CREATE VIEW user_transactions AS
SELECT
	u.id AS user_id,
	u.name,
	t.amount,
	t.created_at,
FROM users u
JOIN transactions t
	ON u.id = t.user_id;
```

Now you can simply execute

```sql
SELECT * FROM user_transactions;
```

A regular view stores the query definition, not a separate copy of the result.

**Materialized View**  
A Materialized View stores the result of a query physically.  
For example, suppose you calculate monthly spending repeatedly

```sql
CREATE MATERIALIZED VIEW monthly_spending AS
SELECT
	user_id, 
	DATE_TRUNC('month', created_at) AS month,
	SUM(amount) AS total_spending
FROM transactions
GROUP BY user_id, DATE_TRUNC('month', created_at);
```

Retrieve the stored result:

```sql
SELECT * FROM monthly_spending;
```

Refresh it when necessary:

```sql
REFRESH MATERIALIZED VIEW monthly_spending;
```

| View | Materialized View |
| :---- | :---- |
| Stores query definition | Stores query result |
| Generally calculated from underlying tables when accessed | Reads previously calculated results |
| Always reflects current underlying data when queried | Can become stale |
| Less storage overhead | Requires additional storage |

**Use case:** Materialized views are useful for expensive reports and analytical queries that don't need to reflect every transaction immediately.

### Connection Pooling

Whenever your application needs to communicate with DB, let say Node.js application communicates with PostgreSQL, it needs a database connection. Creating a new connection for every request is expensive.   
Connection pooling solves this problem by maintaining a reusable collection of database connections.  
The application borrows an available connection, executes its query, and returns the connection to the pool.

**Benefit:**

* Reduces connection creation overhead
* Controls the number of database connections
* Improves resource utilization
* Helps handle concurrent requests

### Stored Procedures and Triggers

**Stored Procedure**  
A stored procedure is a reusable program stored and executed inside the database  
PostgreSQL supports procedures using **PL/pgSQL**

```sql
CREATE PROCEDURE transfer_money(
	sender_id INT,
	receiver_id INT,
	transfer_amount DECIMAL
)
LANGUAGE plpgsql
AS $$
BEGIN
	UPDATE accounts
	SET balance = balance - transfer_amount
	WHERE id = sender_id

	UPDATE accounts
	SET balance = balance + transfer_amount
	WHERE id = receiver_id
END;
$$;
```

Call it using:

```sql
CALL transfer_money(1, 2, 1000)
```

Stored procedures can encapsulate reusable database operations. Transaction handling and validation still need to be designed appropriately.

**Triggers**  
A trigger is a database operation that automatically executes when a specified event occurs.  
For example, whenever a transaction is inserted, we might want to record an audit entry.

```sql
CREATE TRIGGER transaction_audit
AFTER INSERT ON transactions
FOR EACH ROW
EXECUTE FUNCTION log_transaction();
```

Here, `log_transaction()` is a trigger function that you must define separately  
Triggers can execute in response to:

* `INSERT`
* `UPDATE`
* `DELETE`

| Stored Procedure | Trigger |
| :---- | :---- |
| Explicitly called | Automatically executed by an event |
| Called using CALL in PostgreSQL | Associated with a table or event |
| Used for reusable database operations | Used for automatic database actions |

### Backup and Recovery

Databases need protection against data loss.   
Imagine your production database crashes or someone accidently deletes important records.  
Backup and recovery mechanisms help restore data.

Common PostgreSQL mechanisms include:

* **Logical backup:** Export database structures and data using `pg_dump`
* **Physical backup:** Back up database files using supported physical backup mechanisms
* **WAL (Write-Ahead Logging):** Records database changes to support crash recovery and point-in-time recovery when configured with suitable backups and WAL archives

Example logical backup:

```bash
pg_dump -U postgres application_db > backup.sql
```

Restore:

```bash
psql -U postgres application_db < backup.sql
```

