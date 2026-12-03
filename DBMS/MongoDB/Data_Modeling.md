# Data Modeling in MongoDB – Study Notes

Data modeling is the process of deciding how data should be structured, stored, connected and retrieved in MongoDB. MongoDB stores BSON documents. Related information may be embedded in one document or stored separately in collections.

A good model considers query patterns, read/write frequency, relationship size, document growth, consistency and scalability.

## 1. Embedding vs Referencing

### 1.1 Embedding

Embedding stores related information inside a document as a nested document or array.

```javascript
{
  _id: 101,
  name: "Rahul",
  email: "rahul@gmail.com",
  address: {
    street: "Madhapur",
    city: "Hyderabad",
    state: "Telangana",
    pincode: 500081
  }
}
```

The address is embedded inside the customer document.

**Advantages**
- Related information can be retrieved in one query.
- Fewer database operations may be needed.
- Changes within one document can be atomic.
- A natural fit for small data that belongs together.

**Disadvantages**
- Documents can grow very large.
- Repeated embedded data can become inconsistent.
- Large arrays and frequently changing nested information can be difficult to manage.

### 1.2 Referencing

Referencing stores related information separately and connects documents using identifiers.

**Customers collection:**

```javascript
{
  _id: 101,
  name: "Rahul",
  email: "rahul@gmail.com",
  addressId: 501
}
```

**Addresses collection:**

```javascript
{
  _id: 501,
  street: "Madhapur",
  city: "Hyderabad",
  state: "Telangana",
  pincode: 500081
}
```

`addressId` refers to the address document's `_id`.

**Advantages**
- Reduces unnecessary duplication.
- Supports large or shared relationships.
- Related documents can be updated independently.
- Avoids unlimited growth of a parent document.

**Disadvantages**
- Multiple queries or `$lookup` may be required.
- The application must manage the relationship.
- Cross-document consistency may require extra logic or transactions.

### 1.3 Comparison

| Embedding | Referencing |
|---|---|
| Related data in one document | Related data in separate documents |
| Nested documents or arrays | Identifier references |
| Often fewer queries | May require multiple queries or `$lookup` |
| Good for small, bounded data | Good for large, shared or unbounded data |
| Can duplicate information | Can reduce duplication |
| Atomic within one document | Cross-document consistency is more involved |

**Rule of thumb:** Embed data that is frequently accessed together and has manageable growth. Reference data that is large, independently managed, shared, or unbounded.

## 2. One-to-One and One-to-Many Relationships

### 2.1 One-to-One

One document is associated with one corresponding document.

Examples: one user and one profile; one employee and one identity card.

**Users:**

```javascript
{
  _id: 101,
  name: "Rahul",
  email: "rahul@gmail.com"
}
```

**Profiles:**

```javascript
{
  _id: 501,
  userId: 101,
  dateOfBirth: "2002-05-10",
  qualification: "M.Tech",
  phone: "9876543210"
}
```

If profile data is usually accessed with the user, it can be embedded:

```javascript
{
  _id: 101,
  name: "Rahul",
  email: "rahul@gmail.com",
  profile: {
    dateOfBirth: "2002-05-10",
    qualification: "M.Tech",
    phone: "9876543210"
  }
}
```

If profiles are separate, create a unique index to enforce at most one profile per user:

```javascript
db.profiles.createIndex(
  { userId: 1 },
  { unique: true }
);
```

### 2.2 One-to-Many

One document is associated with multiple documents.

Examples: one customer and many orders; one department and many employees.

**Customers:**

```javascript
{
  _id: 101,
  name: "Rahul"
}
```

**Orders:**

```javascript
[
  { _id: 1001, customerId: 101, product: "Laptop", amount: 60000 },
  { _id: 1002, customerId: 101, product: "Mouse", amount: 1000 },
  { _id: 1003, customerId: 101, product: "Keyboard", amount: 2000 }
]
```

#### Option A: Embed a bounded number of child documents

```javascript
{
  _id: 101,
  name: "Rahul",
  orders: [
    { orderId: 1001, product: "Laptop", amount: 60000 },
    { orderId: 1002, product: "Mouse", amount: 1000 }
  ]
}
```

#### Option B: Store the parent ID in each child

```javascript
{
  _id: 1001,
  customerId: 101,
  product: "Laptop",
  amount: 60000
}
```

This is often better when the child collection can grow without a predictable limit.

#### Option C: Store child IDs in the parent

```javascript
{
  _id: 101,
  name: "Rahul",
  orderIds: [1001, 1002, 1003]
}
```

This may suit a bounded list, but an ever-growing reference array is usually unsuitable for unbounded relationships.

| One-to-One | One-to-Many |
|---|---|
| One document relates to one | One document relates to multiple |
| User and profile | Customer and orders |
| Employee and identity card | Department and employees |
| Unique index can enforce one-to-one | Many child documents can share a parent ID |

## 3. Many-to-Many Relationships

A many-to-many relationship means multiple documents in one collection can relate to multiple documents in another.

Examples:
- Students enroll in multiple courses.
- Each course has multiple students.
- Employees work on multiple projects.

### 3.1 Arrays of references

**Students:**

```javascript
{
  _id: 101,
  name: "Rahul",
  courseIds: [201, 202]
}
```

**Courses:**

```javascript
[
  {
    _id: 201,
    courseName: "Python Programming",
    studentIds: [101, 102]
  },
  {
    _id: 202,
    courseName: "MongoDB",
    studentIds: [101, 103]
  }
]
```

If relationships are recorded on both sides, the application must keep both arrays consistent.

### 3.2 Junction collection

A flexible design uses a separate collection for the relationship. It is called a junction or association collection.

**Students:**

```javascript
{ _id: 101, name: "Rahul" }
```

**Courses:**

```javascript
{ _id: 201, courseName: "Python Programming" }
```

**Enrollments:**

```javascript
[
  {
    _id: 1,
    studentId: 101,
    courseId: 201,
    enrollmentDate: "2026-06-10",
    grade: "A"
  },
  {
    _id: 2,
    studentId: 101,
    courseId: 202,
    enrollmentDate: "2026-06-15",
    grade: "B"
  },
  {
    _id: 3,
    studentId: 102,
    courseId: 201,
    enrollmentDate: "2026-06-12",
    grade: "A"
  }
]
```

A junction collection can store relationship details such as grade, enrollment date and status.

Find enrollments for student 101:

```javascript
db.enrollments.find({ studentId: 101 });
```

Find students enrolled in course 201:

```javascript
db.enrollments.find({ courseId: 201 });
```

Join enrollment records with student and course details:

```javascript
db.enrollments.aggregate([
  {
    $lookup: {
      from: "students",
      localField: "studentId",
      foreignField: "_id",
      as: "student"
    }
  },
  {
    $lookup: {
      from: "courses",
      localField: "courseId",
      foreignField: "_id",
      as: "course"
    }
  }
]);
```

Prevent duplicate student-course enrollment records:

```javascript
db.enrollments.createIndex(
  { studentId: 1, courseId: 1 },
  { unique: true }
);
```

**Why use a junction collection?**
- Avoids large reference arrays on both sides.
- Supports large many-to-many relationships.
- Stores attributes about the relationship.
- Makes each association independently manageable.

## 4. Schema Design Patterns

Schema design patterns are reusable ways to organize documents for common application requirements.

### 4.1 Embedded Pattern

Store related data in the parent document.

```javascript
{
  _id: 101,
  name: "Rahul",
  address: {
    city: "Hyderabad",
    pincode: 500081
  }
}
```

Use for profiles, specifications and small related data.

### 4.2 Reference Pattern

Store related entities separately and connect them using identifiers.

```javascript
// Customers
{ _id: 101, name: "Rahul" }

// Orders
{ _id: 1001, customerId: 101, amount: 60000 }
```

Use for large order histories, shared entities and independently managed data.

### 4.3 Attribute Pattern

Useful when documents have varying attributes or many similar fields that need consistent querying.

```javascript
{
  _id: 101,
  name: "Laptop",
  attributes: [
    { key: "color", value: "Silver" },
    { key: "storage", value: "512GB" },
    { key: "processor", value: "Intel i7" }
  ]
}
```

Find products with 512GB storage:

```javascript
db.products.find({
  attributes: {
    $elemMatch: {
      key: "storage",
      value: "512GB"
    }
  }
});
```

### 4.4 Bucket Pattern

Groups related records into one document, commonly by time.

```javascript
{
  _id: 1,
  sensorId: "S101",
  date: ISODate("2026-12-02T10:00:00Z"),
  readings: [
    { time: ISODate("2026-12-02T10:05:00Z"), temperature: 28.5 },
    { time: ISODate("2026-12-02T10:10:00Z"), temperature: 29.0 },
    { time: ISODate("2026-12-02T10:15:00Z"), temperature: 28.8 }
  ]
}
```

Use for IoT readings, stock prices, activity logs and grouped sales. Buckets should be bounded; avoid indefinitely growing arrays.

### 4.5 Computed Pattern

Store values that are expensive or frequent to calculate.

```javascript
{
  _id: 101,
  name: "Laptop",
  reviews: [
    { rating: 4 },
    { rating: 5 },
    { rating: 4 }
  ],
  averageRating: 4.33
}
```

Update the computed average when reviews change.

**Benefit:** faster reads and fewer repeated calculations.  
**Trade-off:** computed values must be maintained and can become stale if updates are missed.

### 4.6 Subset Pattern

Keep frequently accessed data in the main document and store the complete or less frequently accessed data separately.

**Products:**

```javascript
{
  _id: 101,
  name: "Laptop",
  recentReviews: [
    { user: "Rahul", rating: 5 },
    { user: "Priya", rating: 4 },
    { user: "Arjun", rating: 5 }
  ]
}
```

**Reviews:**

```javascript
{
  _id: 1,
  productId: 101,
  user: "Rahul",
  rating: 5,
  comment: "Excellent product"
}
```

The product stores a bounded subset of recent reviews; the reviews collection stores the complete history.

### 4.7 Polymorphic Pattern

Store different but related document types in one collection.

```javascript
[
  {
    _id: 1,
    type: "credit_card",
    amount: 5000,
    cardLastFour: "1234"
  },
  {
    _id: 2,
    type: "upi",
    amount: 2000,
    upiId: "rahul@upi"
  }
]
```

Use for payment methods, employee categories, product types and notification types.

### Pattern summary

| Pattern | Main idea | Example |
|---|---|---|
| Embedded | Store related data together | Customer and address |
| Reference | Connect separate documents | Customer and orders |
| Attribute | Represent varying attributes uniformly | Product specifications |
| Bucket | Group related records | Sensor readings |
| Computed | Store calculated values | Average rating |
| Subset | Keep frequently accessed data in main document | Recent reviews |
| Polymorphic | Store related document types together | Payment types |

## 5. Denormalization Trade-offs

### Normalization

Normalization organizes data to reduce duplication and improve consistency.

**Customers:**

| Customer ID | Name |
|---|---|
| 101 | Rahul |
| 102 | Priya |

**Orders:**

| Order ID | Customer ID | Amount |
|---|---|---:|
| 1001 | 101 | 60000 |
| 1002 | 101 | 1000 |
| 1003 | 102 | 2000 |

Customer information is stored once and referenced by orders.

### Denormalization

Denormalization intentionally duplicates selected information to improve reads or simplify queries.

```javascript
{
  _id: 1001,
  customerId: 101,
  customerName: "Rahul",
  customerEmail: "rahul@gmail.com",
  product: "Laptop",
  amount: 60000
}
```

The order stores a copy of selected customer information, so it can be retrieved without looking up the customer document.

**Advantages**
- Can speed up read operations.
- Can reduce joins or `$lookup` operations.
- Can reduce database requests.
- Can simplify read-heavy queries.

**Disadvantages**
- Uses more storage.
- Makes updates more complicated.
- Duplicated values can become inconsistent.
- May require updates to multiple documents.
- Requires a synchronization strategy.

| Normalization | Denormalization |
|---|---|
| Reduces duplication | Intentionally duplicates selected data |
| Helps consistency | Requires care to avoid stale copies |
| May require lookups | Can reduce lookups |
| Often simplifies updates | Can simplify reads |
| Useful for independently managed data | Useful for read-heavy workloads |

### Historical snapshots

Suppose a customer purchases a laptop for ₹60,000.

```javascript
// Product
{
  _id: 501,
  name: "Laptop",
  price: 60000
}

// Order
{
  _id: 1001,
  productId: 501,
  productName: "Laptop",
  purchasePrice: 60000,
  quantity: 1
}
```

If the current product price later changes to ₹65,000, the historical order should normally preserve the purchase price of ₹60,000. This is intentional denormalization to preserve a business fact at the time of purchase.

**Key idea:** Denormalization trades storage and write complexity for read performance and convenient access.

## 6. Common Schema Anti-Patterns

A schema anti-pattern is a design that causes performance, scalability, consistency or maintenance problems as an application grows.

### 6.1 Massive arrays

Problematic design:

```javascript
{
  _id: 101,
  name: "Rahul",
  orders: [
    // Thousands or millions of order objects
  ]
}
```

Problems: continuous growth, expensive updates and retrieval, and risk of exceeding MongoDB's 16 MiB BSON document size limit.

**Better:** Store orders in a separate collection.

```javascript
{
  _id: 1001,
  customerId: 101,
  product: "Laptop",
  amount: 60000
}
```

### 6.2 Unbounded documents

A product document containing every review can grow indefinitely.

**Better:** Store reviews separately and optionally retain a bounded number of recent reviews using the Subset Pattern.

### 6.3 Excessive nesting

Problematic:

```javascript
{
  user: {
    profile: {
      personal: {
        details: {
          contact: {
            phone: "9876543210"
          }
        }
      }
    }
  }
}
```

This makes queries and updates cumbersome.

Simpler structure, when the business relationship does not require nesting:

```javascript
{
  _id: 101,
  name: "Rahul",
  phone: "9876543210"
}
```

### 6.4 Bloated documents

Storing product details, all reviews, customer history, sales transactions and inventory history in one document causes unnecessary retrieval and complicated updates.

**Better:** Separate independently managed and large datasets. Use projection to retrieve only required fields.

### 6.5 Unnecessary duplication

Copying frequently changing information into many documents without a synchronization strategy can cause inconsistent values.

**Better:** Reference the customer document when the latest email is needed. Preserve a copy only when it serves a clear historical purpose.

### 6.6 Unnecessary referencing

Creating separate collections for every small piece of information can add needless lookups.

If an address is small and always accessed with the user, embedding may be simpler:

```javascript
{
  _id: 101,
  name: "Rahul",
  address: {
    city: "Hyderabad"
  }
}
```

### 6.7 Missing indexes

A query can be slow if it filters a large collection on a field without a suitable index.

```javascript
db.orders.find({ customerId: 101 });
```

Create an index:

```javascript
db.orders.createIndex({ customerId: 1 });
```

Indexes improve relevant reads but consume storage and add write overhead. Design them around actual query patterns.

### Anti-pattern summary

| Anti-pattern | Problem | Better approach |
|---|---|---|
| Massive arrays | Unbounded growth | Separate collection |
| Unbounded documents | Size and performance problems | Bounded subsets |
| Excessive nesting | Difficult queries and updates | Simpler structure |
| Bloated documents | Unnecessary data retrieval | Separate independent data |
| Unnecessary duplication | Inconsistent information | Reference changing data |
| Unnecessary referencing | Too many lookups | Embed small related data |
| Missing indexes | Slow query execution | Index frequently queried fields |

## 7. Case study: E-commerce database design

Consider an e-commerce application with customers, products, orders, reviews and payments.

### Customers

```javascript
{
  _id: 101,
  name: "Rahul",
  email: "rahul@gmail.com",
  address: {
    street: "Madhapur",
    city: "Hyderabad",
    pincode: 500081
  }
}
```

**Choice:** Embed the small address because it is commonly retrieved with customer details.

### Products

```javascript
{
  _id: 501,
  name: "Laptop",
  price: 60000,
  category: "Electronics",
  specifications: {
    ram: "16GB",
    storage: "512GB SSD",
    processor: "Intel i7"
  },
  averageRating: 4.5
}
```

**Choice:** Embed product specifications and store a computed average rating.

### Orders

```javascript
{
  _id: 1001,
  customerId: 101,
  orderDate: ISODate("2026-12-02T10:00:00Z"),
  status: "Delivered",
  items: [
    {
      productId: 501,
      productName: "Laptop",
      priceAtPurchase: 60000,
      quantity: 1
    },
    {
      productId: 502,
      productName: "Mouse",
      priceAtPurchase: 1000,
      quantity: 2
    }
  ],
  totalAmount: 62000
}
```

**Choices:**
- Reference the customer.
- Embed order items because they belong to that order and are commonly retrieved with it.
- Preserve product names and prices as historical snapshots.
- Store the computed total for convenient retrieval.

### Reviews

```javascript
{
  _id: 1,
  productId: 501,
  customerId: 101,
  rating: 5,
  comment: "Excellent laptop",
  createdAt: ISODate("2026-12-02T10:00:00Z")
}
```

**Choice:** Keep reviews separately because a product can accumulate many reviews.

### Payments

```javascript
{
  _id: 2001,
  orderId: 1001,
  paymentMethod: "UPI",
  amount: 62000,
  status: "Success",
  transactionId: "TXN10001"
}
```

**Choice:** Reference the order because payment records are independently managed.

### Design summary

| Collection | Modeling choice | Reason |
|---|---|---|
| Customers | Embed address | Small and commonly accessed together |
| Products | Embed specifications | Specifications belong to product |
| Products | Store computed rating | Avoid repeated calculation |
| Orders | Reference customer | Customer may have many orders |
| Orders | Embed order items | Items belong to one order |
| Orders | Snapshot purchase price | Preserve transaction history |
| Reviews | Separate collection | Can grow without bound |
| Payments | Reference order | Independently managed records |

This design combines embedding, referencing and denormalization.

## 8. Interview questions and answers

1. **What is data modeling?** Organizing documents, collections and relationships to meet application requirements and optimize performance.
2. **Embedding vs referencing?** Embedding stores related data inside one document; referencing connects separate documents using identifiers.
3. **Does MongoDB support relationships?** Yes, through embedding, references and operations such as `$lookup`.
4. **When should embedding be used?** When related data is small, bounded and frequently accessed together.
5. **When should referencing be used?** When data is large, independently updated, shared or unbounded.
6. **What is one-to-many?** One document is associated with multiple documents, such as one customer and many orders.
7. **What is many-to-many?** Multiple documents in each collection can be related, such as students and courses.
8. **What is a junction collection?** A collection storing associations between two entity collections, often with relationship attributes.
9. **What is denormalization?** Intentional duplication of selected data to improve reads or simplify queries.
10. **What is the Bucket Pattern?** Grouping related records into one document, often by time.
11. **What is the Subset Pattern?** Keeping frequently accessed data in a primary document while storing the complete dataset separately.
12. **What is a schema anti-pattern?** A design that creates performance, scalability, consistency or maintenance problems.
13. **What is MongoDB's maximum BSON document size?** 16 MiB.
14. **What factors guide schema design?** Query patterns, read/write frequency, relationship cardinality, document growth, consistency, indexes and scalability.

## 9. Practice: choose a suitable design

| Scenario | Suggested approach | Reason |
|---|---|---|
| User has a small address always shown with user | Embedding | Small and commonly accessed together |
| Customer can place millions of orders | Referencing | Unbounded one-to-many relationship |
| Students enroll in courses; each enrollment has a grade | Junction collection | Many-to-many with relationship attributes |
| Product has thousands of reviews; page shows latest three | Subset Pattern | Bounded recent subset in product |
| Average rating is requested frequently | Computed Pattern | Avoid repeated calculations |
| IoT device produces millions of timestamped readings | Bucket Pattern | Group readings into bounded time buckets |

## 10. Quick revision

| Topic | Remember |
|---|---|
| Embedding | Store related data inside the same document |
| Referencing | Connect separate documents using identifiers |
| One-to-one | One user → one profile |
| One-to-many | One customer → many orders |
| Many-to-many | Many students ↔ many courses |
| Junction collection | Stores many-to-many associations |
| Attribute Pattern | Handles varying attributes |
| Bucket Pattern | Groups records into bounded buckets |
| Computed Pattern | Stores frequently needed calculated values |
| Subset Pattern | Keeps frequently accessed data in main document |
| Polymorphic Pattern | Stores related document types in one collection |
| Denormalization | Duplicates selected data to improve reads |
| Anti-pattern | Design that causes performance or maintenance issues |

**Interview principle:** MongoDB schema design should be driven by how the application reads and writes data, not simply by converting relational tables into MongoDB collections.
