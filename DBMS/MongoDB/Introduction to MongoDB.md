# 1. Document Model vs. Relational Model

Databases are used to store, organize, retrieve and manage application
data. Two common database models are the relational model and the
document model.

## 1.1 Relational Model

A relational database stores data in tables. Each table contains rows
and columns.

Example: a `Students` table.

  student_id   name      age department
  ------------ ------- ----- ------------
  101          Rahul      22 CSE
  102          Priya      23 ECE
  103          Arjun      21 CSE

-   A **table** represents an entity or a category of data.
-   A **row** represents one record.
-   A **column** represents an attribute.
-   A **primary key** uniquely identifies a row.
-   A **foreign key** represents a relationship between tables.

In a relational database, related information is often distributed
across multiple tables and connected using keys and joins.

## 1.2 Document Model

MongoDB uses a document-oriented data model. Data is stored as
documents, which are similar to JSON objects.

Example:

``` javascript
{
  _id: 101,
  name: "Rahul",
  age: 22,
  department: "CSE",
  skills: ["Python", "Java", "MongoDB"],
  address: {
    city: "Hyderabad",
    state: "Telangana"
  }
}
```

A document can contain: - Key-value pairs. - Strings, numbers and
Boolean values. - Arrays. - Embedded documents. - Dates and other BSON
data types.

Related information can often be stored together in one document.

## 1.3 Comparison

| Feature | Relational Model | Document Model |
|---|---|---|
| Data organization | Tables | Collections and documents |
| Record | Row | Document |
| Attribute | Column | Field |
| Structure | Usually predefined schema | Flexible document structure |
| Relationships | Foreign keys and joins | Embedding and referencing |
| Data format | Rows and columns | BSON documents |
| Typical systems | MySQL, PostgreSQL, Oracle | MongoDB |
| Schema changes | Often require table alterations | Documents in a collection can have different fields |


## 1.4 When to Use Each Model

Use a relational database when: - Data has a strongly structured
schema. - Complex relationships and joins are central. - Strong
relational constraints are important. - The application relies heavily
on multi-table transactions.

Use a document database when: - Application data naturally fits nested
objects. - Records may have different fields. - Related data is
frequently read together. - Flexible schema evolution is useful.

**Important:** MongoDB is not completely schema-less. It allows flexible
document structures, but applications can enforce validation rules.

------------------------------------------------------------------------

# 2. BSON and Supported Data Types

## 2.1 What is BSON?

BSON stands for **Binary JSON**. It is a binary-encoded serialization
format used by MongoDB to store documents.

MongoDB presents documents in a JSON-like format, but stores them
internally using BSON.

Example document:

``` javascript
{
  name: "Rahul",
  age: 22,
  isActive: true
}
```

BSON supports additional data types that ordinary JSON does not
represent natively, such as ObjectId, Date, Binary Data and Decimal128.

## 2.2 BSON Data Types

  | BSON Type | Description | Example |
|---|---|---|
| String | Text | `"Rahul"` |
| Double | 64-bit floating-point number | `85.5` |
| Int32 | 32-bit integer | `NumberInt(25)` |
| Int64 / Long | 64-bit integer | `NumberLong("9000000000")` |
| Decimal128 | High-precision decimal | `NumberDecimal("99.95")` |
| Boolean | True or false | `true` |
| ObjectId | Unique identifier type | `ObjectId()` |
| Date | Date and time | `ISODate("2026-12-01T00:00:00Z")` |
| Array | Ordered list of values | `["Python", "Java"]` |
| Embedded Document | Nested document | `{city: "Hyderabad"}` |
| Null | Null value | `null` |
| Binary Data | Binary content | BSON binary value |
| Timestamp | Internal timestamp type | `Timestamp()` |
| Regular Expression | Pattern matching | `/^Rah/` |
| MinKey | Lower comparison boundary | `MinKey()` |
| MaxKey | Upper comparison boundary | `MaxKey()` |

Other BSON types include JavaScript code and deprecated or specialized
legacy types.

## 2.3 Example Using Different Data Types

``` javascript
db.students.insertOne({
  name: "Rahul",
  age: NumberInt(22),
  cgpa: 8.25,
  isActive: true,
  skills: ["Python", "Java", "MongoDB"],
  address: {
    city: "Hyderabad",
    state: "Telangana"
  },
  joiningDate: ISODate("2026-06-01T00:00:00Z"),
  _id: ObjectId()
})
```

## 2.4 JSON vs. BSON

| JSON | BSON |
|---|---|
| Text-based format | Binary-encoded format |
| Common data types are limited | Supports additional types |
| Human-readable | Not directly human-readable as raw bytes |
| Common interchange format | MongoDB's document storage and wire representation |

BSON is designed to support efficient encoding, decoding and querying.
It is not accurate to assume BSON is always smaller or faster than JSON
in every situation.

------------------------------------------------------------------------

# 3. Databases, Collections and Documents

MongoDB organizes information using a hierarchy:

**MongoDB deployment → Database → Collection → Document → Field**

## 3.1 Database

A database is a container that stores collections.

Example:

``` javascript
use collegeDB
```

This switches to the `collegeDB` database, creating it when data is
first written if it does not already exist.

List databases:

``` javascript
show dbs
```

Check the current database:

``` javascript
db
```

## 3.2 Collection

A collection is a group of MongoDB documents. It is broadly comparable
to a table in a relational database.

Create a collection:

``` javascript
db.createCollection("students")
```

List collections:

``` javascript
show collections
```

MongoDB can also create a collection automatically when a document is
first inserted into it.

## 3.3 Document

A document is an individual record stored in a collection.

``` javascript
{
  _id: ObjectId("..."),
  name: "Rahul",
  age: 22,
  department: "CSE"
}
```

Here: - `_id`, `name`, `age` and `department` are fields. - The values
are the field values. - The complete object is one document.

## 3.4 Relational Database Mapping

  | Relational Database | MongoDB |
|---|---|
| Database | Database |
| Table | Collection |
| Row | Document |
| Column | Field |
| Primary key | `_id` |
| Join | `$lookup` aggregation stage or application-level reference handling |

------------------------------------------------------------------------

# 4. MongoDB Installation and `mongosh`

## 4.1 MongoDB Components

The main components used in a local MongoDB setup are:

1.  **MongoDB Server (`mongod`)** -- The database server process. It
    stores data and handles database requests.
2.  **MongoDB Shell (`mongosh`)** -- A command-line JavaScript
    environment used to interact with MongoDB.
3.  **MongoDB Compass** -- A graphical user interface for viewing and
    managing databases and documents.

## 4.2 Installation Overview on Windows

1.  Open the official MongoDB Community Server download page:
    https://www.mongodb.com/try/download/community
2.  Select Windows and the appropriate installer package.
3.  Run the installer.
4.  Follow the installation steps and configure MongoDB as a Windows
    service if desired.
5.  Install MongoDB Shell (`mongosh`) if it is not included in the
    server installation.
6.  Optionally install MongoDB Compass.

Official shell download: https://www.mongodb.com/try/download/shell

## 4.3 Verify Installation

Open Command Prompt or PowerShell:

``` powershell
mongod --version
mongosh --version
```

If the commands are not recognized, check whether MongoDB's `bin`
directory is included in the system PATH.

## 4.4 Connect to a Local MongoDB Server

Start the MongoDB service if it is not already running, then execute:

``` powershell
mongosh
```

The default local connection commonly uses:

``` text
mongodb://localhost:27017
```

The default MongoDB port is `27017`.

## 4.5 Useful `mongosh` Commands

``` javascript
show dbs
use collegeDB
db
show collections
db.students.find()
db.students.findOne()
db.students.countDocuments()
db.students.drop()
db.dropDatabase()
```

-   `show dbs`: Lists databases.
-   `use collegeDB`: Switches to a database.
-   `db`: Displays the current database.
-   `show collections`: Lists collections.
-   `find()`: Retrieves documents.
-   `countDocuments()`: Counts documents matching a filter.
-   `drop()`: Drops a collection.
-   `dropDatabase()`: Drops the current database.

**Caution:** `drop()` and `dropDatabase()` are destructive operations.

------------------------------------------------------------------------

# 5. MongoDB Atlas Cluster Setup

## 5.1 What is MongoDB Atlas?

MongoDB Atlas is MongoDB's managed cloud database service. It allows
developers to create and manage MongoDB deployments without managing the
underlying database servers themselves.

Atlas provides: - Cloud-hosted MongoDB clusters. - Database users and
access controls. - Network access configuration. - Monitoring and
backups, depending on the plan. - Connection strings for applications.

Official website: https://www.mongodb.com/atlas

## 5.2 Basic Cluster Setup

1.  Open MongoDB Atlas and create an account or sign in.
2.  Create a project.
3.  Choose the option to build a database.
4.  Select an available cluster deployment option and cloud
    provider/region.
5.  Configure the cluster and create it.
6.  Create a database user with a strong password.
7.  Configure Network Access to allow connections from the required IP
    address.
8.  Open the cluster's Connect option.
9.  Choose the MongoDB Shell or Drivers connection method.
10. Copy the connection string and replace its placeholders with the
    required credentials.

Example connection-string format:

``` text
mongodb+srv://<username>:<password>@<cluster-host>/<database>
```

Never publish a connection string containing real credentials.

## 5.3 Connect Using `mongosh`

``` powershell
mongosh "mongodb+srv://<cluster-host>/<database>" --username <username>
```

Enter the password when prompted if requested.

## 5.4 Security Best Practices

-   Use a strong database password.
-   Grant only the permissions required by the application.
-   Allow only trusted IP addresses.
-   Do not commit credentials to Git.
-   Store secrets in environment variables or a secrets manager.
-   Rotate credentials when they are exposed.

------------------------------------------------------------------------

# 6. `_id` Field and ObjectId

## 6.1 What is `_id`?

Every MongoDB document in a standard collection has a unique `_id`
field.

It acts as the document's primary identifier.

Example:

``` javascript
{
  _id: ObjectId("656f1a2b3c4d5e6f7a8b9c0d"),
  name: "Rahul",
  age: 22
}
```

If an inserted document does not contain `_id`, MongoDB normally
generates an ObjectId automatically.

The `_id` field must be unique within its collection.

## 6.2 What is ObjectId?

ObjectId is a BSON type commonly used for MongoDB document identifiers.

Example:

``` javascript
ObjectId("656f1a2b3c4d5e6f7a8b9c0d")
```

A standard ObjectId is 12 bytes long and is conventionally represented
by 24 hexadecimal characters.

Its components are: - 4 bytes: timestamp in seconds. - 5 bytes:
process-unique random value. - 3 bytes: incrementing counter.

ObjectIds are designed to be highly likely to be unique, but they should
not be treated as a substitute for a security token or secret.

## 6.3 Generate an ObjectId

``` javascript
ObjectId()
```

## 6.4 Find a Document by ObjectId

``` javascript
db.students.findOne({
  _id: ObjectId("656f1a2b3c4d5e6f7a8b9c0d")
})
```

ObjectId is a BSON type. A string containing the same hexadecimal
characters is not the same type.

## 6.5 Custom `_id`

MongoDB also allows applications to supply their own `_id` values.

``` javascript
db.students.insertOne({
  _id: 101,
  name: "Rahul",
  age: 22
})
```

The chosen `_id` value must be unique in that collection.

------------------------------------------------------------------------