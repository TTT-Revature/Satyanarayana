# 7. `insertOne()` and `insertMany()`

These methods insert documents into a collection.

## 7.1 `insertOne()`

Inserts one document.

Syntax:

``` javascript
db.collectionName.insertOne(document)
```

Example:

``` javascript
db.students.insertOne({
  name: "Rahul",
  age: 22,
  department: "CSE",
  marks: 85
})
```

If `_id` is omitted, MongoDB generates one.

## 7.2 `insertMany()`

Inserts multiple documents.

Syntax:

``` javascript
db.collectionName.insertMany([document1, document2])
```

Example:

``` javascript
db.students.insertMany([
  {
    name: "Priya",
    age: 23,
    department: "ECE",
    marks: 92
  },
  {
    name: "Arjun",
    age: 21,
    department: "CSE",
    marks: 78
  }
])
```

## 7.3 Ordered and Unordered Inserts

By default, `insertMany()` uses ordered insertion.

``` javascript
db.students.insertMany(
  [
    { _id: 201, name: "A" },
    { _id: 202, name: "B" },
    { _id: 201, name: "C" }
  ],
  { ordered: true }
)
```

If an error occurs, ordered insertion stops at the failing operation;
earlier successful inserts are not automatically rolled back.

With unordered insertion:

``` javascript
db.students.insertMany(
  [
    { _id: 301, name: "D" },
    { _id: 301, name: "E" },
    { _id: 302, name: "F" }
  ],
  { ordered: false }
)
```

MongoDB attempts the remaining inserts even if one fails. The operation
may still report write errors.

## 7.4 `insertOne()` vs. `insertMany()`

  | Feature | `insertOne()` | `insertMany()` |
|---|---|---|
| Documents | One | Multiple |
| Input | Document | Array of documents |
| Use case | Single record | Bulk insertion |
| Generated `_id` | Yes, when omitted | Yes, for documents where omitted |

------------------------------------------------------------------------

# 8. `find()` and `findOne()`

MongoDB provides methods to retrieve documents from a collection.

## 8.1 Sample Dataset

Use this database and insert the following sample records:

``` javascript
use collegeDB

db.students.insertMany([
  {
    name: "Rahul",
    age: 22,
    department: "CSE",
    marks: 85,
    city: "Hyderabad",
    skills: ["Python", "Java", "MongoDB"],
    isActive: true
  },
  {
    name: "Priya",
    age: 23,
    department: "ECE",
    marks: 92,
    city: "Chennai",
    skills: ["Java", "SQL"],
    isActive: true
  },
  {
    name: "Arjun",
    age: 21,
    department: "CSE",
    marks: 78,
    city: "Hyderabad",
    skills: ["Python", "React"],
    isActive: false
  },
  {
    name: "Kiran",
    age: 22,
    department: "IT",
    marks: 88,
    city: "Bangalore",
    skills: ["MongoDB", "Node.js"],
    isActive: true
  },
  {
    name: "Sneha",
    age: 24,
    department: "ECE",
    marks: 95,
    city: "Hyderabad",
    skills: ["Python", "Java", "SQL"],
    isActive: true
  }
])
```

If you rerun this insertion script, duplicate records may be created.
Use a fresh collection or clear the test data first.

## 8.2 `find()`

Retrieves all documents matching a filter. With no filter, it returns
all documents.

Syntax:

``` javascript
db.collectionName.find(query, projection)
```

Examples:

``` javascript
// Retrieve all students
db.students.find()

// Find CSE students
db.students.find({ department: "CSE" })

// Find students aged 22
db.students.find({ age: 22 })

// Find students scoring above 85
db.students.find({ marks: { $gt: 85 } })
```

`find()` returns a cursor, which can be iterated or further modified
using methods such as `sort()`, `limit()` and `skip()`.

## 8.3 `findOne()`

Returns one matching document or `null` if no document matches.

Syntax:

``` javascript
db.collectionName.findOne(query, projection)
```

Examples:

``` javascript
db.students.findOne()
db.students.findOne({ name: "Rahul" })
db.students.findOne({ marks: { $gt: 90 } })
```

Without sorting, do not rely on which matching document is returned.

## 8.4 Projection

Projection controls which fields are returned.

Include selected fields:

``` javascript
db.students.find(
  {},
  { name: 1, marks: 1 }
)
```

Exclude `_id`:

``` javascript
db.students.find(
  {},
  { name: 1, marks: 1, _id: 0 }
)
```

Exclude a field:

``` javascript
db.students.find(
  {},
  { city: 0 }
)
```

Generally, inclusion and exclusion projections cannot be mixed, except
for excluding `_id` in an inclusion projection.

## 8.5 `find()` vs. `findOne()`

  | Feature | `find()` | `findOne()` |
|---|---|---|
| Result | Cursor | One document or null |
| Number of results | Zero or more | Zero or one |
| Projection | Supported | Supported |
| Further cursor operations | Yes | No cursor returned |

------------------------------------------------------------------------

# 9. Comparison and Logical Query Operators

Query operators allow applications to retrieve documents that satisfy
conditions.

## 9.1 Comparison Operators

  Operator   Meaning
  ---------- ----------------------------------------
  `$eq`      Equal to
  `$ne`      Not equal to
  `$gt`      Greater than
  `$gte`     Greater than or equal to
  `$lt`      Less than
  `$lte`     Less than or equal to
  `$in`      Matches any value in an array
  `$nin`     Matches none of the values in an array

### `$eq` -- Equal To

``` javascript
db.students.find({
  department: { $eq: "CSE" }
})
```

Equivalent shorthand:

``` javascript
db.students.find({ department: "CSE" })
```

### `$ne` -- Not Equal To

``` javascript
db.students.find({
  department: { $ne: "CSE" }
})
```

`$ne` can also match documents where the field does not exist.

### `$gt` -- Greater Than

``` javascript
db.students.find({
  marks: { $gt: 85 }
})
```

### `$gte` -- Greater Than or Equal To

``` javascript
db.students.find({
  marks: { $gte: 85 }
})
```

### `$lt` -- Less Than

``` javascript
db.students.find({
  age: { $lt: 23 }
})
```

### `$lte` -- Less Than or Equal To

``` javascript
db.students.find({
  marks: { $lte: 85 }
})
```

### `$in` -- Match Any Value

``` javascript
db.students.find({
  department: {
    $in: ["CSE", "ECE"]
  }
})
```

### `$nin` -- Match None of the Values

``` javascript
db.students.find({
  department: {
    $nin: ["CSE", "ECE"]
  }
})
```

`$nin` can also match documents where the field does not exist.

## 9.2 Logical Operators

  Operator   Meaning
  ---------- ---------------------------------------
  `$and`     All conditions must be true
  `$or`      At least one condition must be true
  `$not`     Negates a field-level condition
  `$nor`     None of the conditions should be true

### `$and`

``` javascript
db.students.find({
  $and: [
    { department: "CSE" },
    { marks: { $gt: 80 } }
  ]
})
```

MongoDB also supports implicit AND:

``` javascript
db.students.find({
  department: "CSE",
  marks: { $gt: 80 }
})
```

### `$or`

``` javascript
db.students.find({
  $or: [
    { department: "CSE" },
    { marks: { $gt: 90 } }
  ]
})
```

### `$not`

``` javascript
db.students.find({
  marks: {
    $not: { $gt: 85 }
  }
})
```

`$not` can also match documents where the field is missing. Use
`$exists` when field presence must be required.

### `$nor`

``` javascript
db.students.find({
  $nor: [
    { department: "CSE" },
    { marks: { $gt: 90 } }
  ]
})
```

This returns documents that fail both listed conditions.

## 9.3 Combining Operators

Find students in CSE or ECE who scored at least 85:

``` javascript
db.students.find({
  department: { $in: ["CSE", "ECE"] },
  marks: { $gte: 85 }
})
```

Find active students from Hyderabad with marks above 80:

``` javascript
db.students.find({
  city: "Hyderabad",
  marks: { $gt: 80 },
  isActive: true
})
```

------------------------------------------------------------------------

# 10. Update Operators -- `$set`, `$inc`, `$unset`

Update operators modify fields without replacing the entire document.

## 10.1 `$set`

Assigns a value to a field. If the field does not exist, it is created.

``` javascript
db.students.updateOne(
  { name: "Rahul" },
  {
    $set: { marks: 90 }
  }
)
```

Update multiple fields:

``` javascript
db.students.updateOne(
  { name: "Rahul" },
  {
    $set: {
      marks: 95,
      city: "Bangalore",
      department: "IT"
    }
  }
)
```

Update a nested field using dot notation:

``` javascript
db.students.updateOne(
  { name: "Rahul" },
  {
    $set: {
      "address.city": "Chennai"
    }
  }
)
```

## 10.2 `$inc`

Increments or decrements a numeric field.

``` javascript
db.students.updateOne(
  { name: "Rahul" },
  {
    $inc: { marks: 5 }
  }
)
```

Decrease stock:

``` javascript
db.products.updateOne(
  { productName: "Laptop" },
  {
    $inc: { stock: -2 }
  }
)
```

If the field does not exist, `$inc` creates it with the specified
amount. It errors if the existing value is not numeric or is null.

## 10.3 `$unset`

Removes a field from a document.

``` javascript
db.students.updateOne(
  { name: "Rahul" },
  {
    $unset: { city: "" }
  }
)
```

Remove multiple fields:

``` javascript
db.students.updateOne(
  { name: "Rahul" },
  {
    $unset: {
      city: "",
      email: ""
    }
  }
)
```

## 10.4 Comparison

| Operator | Purpose | Example |
|---|---|---|
| `$set` | Assigns a value | `{ $set: {marks: 90} }` |
| `$inc` | Increments/decrements a number | `{ $inc: {marks: 5} }` |
| `$unset` | Removes a field | `{ $unset: {city: ""} }` |
## 10.5 Combining Update Operators

``` javascript
db.students.updateOne(
  { name: "Rahul" },
  {
    $set: {
      department: "IT",
      isActive: true
    },
    $inc: {
      marks: 5,
      age: 1
    },
    $unset: {
      temporaryField: ""
    }
  }
)
```

A single-document update is atomic.

------------------------------------------------------------------------

# 11. Array Update Operators -- `$push`, `$pull`, `$addToSet`

MongoDB supports arrays as field values.

Example:

``` javascript
{
  name: "Rahul",
  skills: ["Python", "Java", "MongoDB"]
}
```

## 11.1 `$push`

Adds an element to an array. It permits duplicates.

``` javascript
db.students.updateOne(
  { name: "Rahul" },
  {
    $push: { skills: "React" }
  }
)
```

Add multiple values with `$each`:

``` javascript
db.students.updateOne(
  { name: "Rahul" },
  {
    $push: {
      skills: {
        $each: ["React", "Node.js", "Express"]
      }
    }
  }
)
```

Insert at the beginning:

``` javascript
db.students.updateOne(
  { name: "Rahul" },
  {
    $push: {
      skills: {
        $each: ["HTML", "CSS"],
        $position: 0
      }
    }
  }
)
```

## 11.2 `$pull`

Removes all array elements matching a specified value or condition.

Remove Java:

``` javascript
db.students.updateOne(
  { name: "Rahul" },
  {
    $pull: { skills: "Java" }
  }
)
```

Remove all scores below 60:

``` javascript
db.students.updateOne(
  { name: "Rahul" },
  {
    $pull: {
      scores: { $lt: 60 }
    }
  }
)
```

Remove an embedded course object:

``` javascript
db.students.updateOne(
  { name: "Rahul" },
  {
    $pull: {
      courses: { courseName: "Java" }
    }
  }
)
```

## 11.3 `$addToSet`

Adds an element only if an equal element is not already present.

``` javascript
db.students.updateOne(
  { name: "Rahul" },
  {
    $addToSet: { skills: "MongoDB" }
  }
)
```

Add multiple unique values:

``` javascript
db.students.updateOne(
  { name: "Rahul" },
  {
    $addToSet: {
      skills: {
        $each: ["React", "Node.js", "Python"]
      }
    }
  }
)
```

For embedded documents, equality is based on the complete document
value, including field values and field order.

## 11.4 Comparison

-----------------------------------------------------------------------
| Feature | `$push` | `$pull` | `$addToSet` |
|---|---|---|---|
| Purpose | Adds elements | Removes matching elements | Adds unique elements |
| Allows duplicate additions | Yes | Not applicable | No |
| Supports `$each` | Yes | No | Yes |
| Common use | Add comments | Remove comments | Maintain unique skills |
------------------------------------------------------------------------

# 12. `updateOne()`, `updateMany()` and `replaceOne()`

## 12.1 `updateOne()`

Updates the first document matching a filter.

Syntax:

``` javascript
db.collectionName.updateOne(
  filter,
  update,
  options
)
```

Example:

``` javascript
db.students.updateOne(
  { name: "Rahul" },
  {
    $set: { marks: 95 }
  }
)
```

Typical result:

``` javascript
{
  acknowledged: true,
  matchedCount: 1,
  modifiedCount: 1
}
```

-   `acknowledged`: Whether the write was acknowledged.
-   `matchedCount`: Number of matched documents.
-   `modifiedCount`: Number of documents actually modified.

A matching document may produce `modifiedCount: 0` if its values were
already the requested values.

## 12.2 `updateMany()`

Updates all documents matching the filter.

``` javascript
db.students.updateMany(
  { department: "CSE" },
  {
    $set: { department: "Computer Science" }
  }
)
```

Increase marks for all active students:

``` javascript
db.students.updateMany(
  { isActive: true },
  {
    $inc: { marks: 5 }
  }
)
```

An empty filter matches all documents:

``` javascript
db.students.updateMany(
  {},
  {
    $set: { college: "ABC Engineering College" }
  }
)
```

Use empty filters carefully.

## 12.3 `replaceOne()`

Replaces the complete matching document, except that MongoDB preserves
the existing `_id` when the replacement omits it.

``` javascript
db.students.replaceOne(
  { _id: 101 },
  {
    name: "Rahul Kumar",
    age: 23,
    department: "IT"
  }
)
```

Fields not included in the replacement document are removed.

The replacement document cannot contain update operators such as `$set`.

## 12.4 Comparison

| Feature | `updateOne()` | `updateMany()` | `replaceOne()` |
|---|---|---|---|
| Matching documents | First match | All matches | First match |
| Partial update | Yes | Yes | No |
| Update operators | Yes | Yes | No; takes replacement document |
| Upsert support | Yes | Yes | Yes |


# 13. `deleteOne()` and `deleteMany()`

## 13.1 `deleteOne()`

Deletes the first document matching the filter.

``` javascript
db.students.deleteOne({
  name: "Rahul"
})
```

Delete by identifier:

``` javascript
db.students.deleteOne({
  _id: 101
})
```

Typical result:

``` javascript
{
  acknowledged: true,
  deletedCount: 1
}
```

If multiple documents match, only one is deleted. Without a sort-based
selection mechanism, do not assume which matching document is selected.

## 13.2 `deleteMany()`

Deletes all documents matching the filter.

``` javascript
db.students.deleteMany({
  isActive: false
})
```

Delete students with marks below 40:

``` javascript
db.students.deleteMany({
  marks: { $lt: 40 }
})
```

Delete all documents:

``` javascript
db.students.deleteMany({})
```

This removes all documents but leaves the collection itself.

Drop the collection:

``` javascript
db.students.drop()
```

Drop the current database:

``` javascript
db.dropDatabase()
```

## 13.3 Comparison

 | Feature | `deleteOne()` | `deleteMany()` |
|---|---|---|
| Number deleted | At most one | All matching documents |
| Empty filter | Deletes one document | Deletes all documents |
| Result | `deletedCount` | `deletedCount` |

**Warning:** Always inspect deletion filters before running destructive commands.

------------------------------------------------------------------------

# 14. Upserts and Find-and-Modify Operations

## 14.1 What is Upsert?

Upsert combines update and insert.

-   If a matching document exists, MongoDB updates it.
-   If no matching document exists, MongoDB inserts a new document.

The `upsert` option is false by default.

## 14.2 Upsert with `updateOne()`

Syntax:

``` javascript
db.collectionName.updateOne(
  filter,
  update,
  { upsert: true }
)
```

Update a product if it exists, otherwise insert it:

``` javascript
db.products.updateOne(
  { productName: "Keyboard" },
  {
    $set: {
      price: 1500,
      stock: 25,
      category: "Accessories"
    }
  },
  { upsert: true }
)
```

When no match exists, the inserted document is constructed from
applicable equality filter fields and the update changes.

The result can include an `upsertedId`.

## 14.3 Upsert with `$inc`

``` javascript
db.products.updateOne(
  { productName: "Mouse" },
  {
    $inc: { stock: 10 }
  },
  { upsert: true }
)
```

If Mouse exists, stock increases by 10. If it does not exist, a new
document is created with the applicable filter fields and stock value.

## 14.4 Upsert with `updateMany()`

``` javascript
db.students.updateMany(
  { department: "AIML" },
  {
    $set: { college: "ABC College" }
  },
  { upsert: true }
)
```

If matches exist, all are updated. If none exist, one document is
inserted.

## 14.5 Upsert with `replaceOne()`

``` javascript
db.products.replaceOne(
  { productName: "Monitor" },
  {
    productName: "Monitor",
    price: 12000,
    stock: 15
  },
  { upsert: true }
)
```

If a match exists, it is replaced; otherwise, a new document is
inserted.

## 14.6 Upsert Summary

| Situation | `upsert: false` | `upsert: true` |
|---|---|---|
| Matching document exists | Update | Update |
| No matching document | No insertion | Insert |
| Default | Yes | No |

## 14.7 Traditional `findAndModify()`

`findAndModify` finds a document and performs an update or removal as
one atomic document operation.

Traditional command form:

``` javascript
db.collection.findAndModify({
  query: {},
  update: {},
  new: true,
  upsert: false
})
```

Important options:

  Option     Purpose
  ---------- -------------------------------------------
  `query`    Selects the document
  `update`   Specifies the update
  `new`      Returns the updated document when true
  `upsert`   Inserts when no match exists
  `remove`   Removes the selected document when true
  `sort`     Selects among multiple matching documents

Example:

``` javascript
db.students.findAndModify({
  query: { name: "Rahul" },
  update: {
    $inc: { marks: 5 }
  },
  new: true
})
```

`new: true` returns the document after the update. `new: false` returns
the document before the update.

## 14.8 Modern Method: `findOneAndUpdate()`

``` javascript
db.students.findOneAndUpdate(
  { name: "Rahul" },
  {
    $inc: { marks: 5 }
  },
  {
    returnDocument: "after"
  }
)
```

Use `returnDocument: "before"` to return the pre-update document.

With upsert:

``` javascript
db.students.findOneAndUpdate(
  { name: "Kiran" },
  {
    $set: {
      age: 22,
      department: "CSE"
    }
  },
  {
    upsert: true,
    returnDocument: "after"
  }
)
```

## 14.9 Related Methods

Find and delete:

``` javascript
db.students.findOneAndDelete({
  name: "Rahul"
})
```

Find and replace:

``` javascript
db.students.findOneAndReplace(
  { name: "Rahul" },
  {
    name: "Rahul Kumar",
    age: 23,
    department: "IT"
  },
  {
    returnDocument: "after"
  }
)
```

## 14.10 `updateOne()` vs. `findOneAndUpdate()`

  -----------------------------------------------------------------------
  | Feature | `updateOne()` | `findOneAndUpdate()` |
|---|---|---|
| Main purpose | Update a matching document | Find and update one document |
| Return | Write-result information | Document before or after update |
| Upsert | Supported | Supported |
| Single-document atomicity | Yes | Yes |
| Useful when | Only update status is needed | Updated document is also needed |

  -----------------------------------------------------------------------

A single-document operation is atomic. Multi-document updates are not
automatically atomic as a whole; use transactions when a group of
changes across documents must succeed or fail together.

------------------------------------------------------------------------

# 15. Complete MongoDB CRUD Summary

CRUD stands for Create, Read, Update and Delete.

 | Operation | MongoDB Method | Purpose |
|---|---|---|
| Create | `insertOne()` | Insert one document |
| Create | `insertMany()` | Insert multiple documents |
| Read | `find()` | Retrieve matching documents |
| Read | `findOne()` | Retrieve one matching document |
| Update | `updateOne()` | Update one matching document |
| Update | `updateMany()` | Update all matching documents |
| Update | `replaceOne()` | Replace one matching document |
| Delete | `deleteOne()` | Delete one matching document |
| Delete | `deleteMany()` | Delete all matching documents |
| Read + Update | `findOneAndUpdate()` | Find and update, returning a document |
| Read + Delete | `findOneAndDelete()` | Find and delete, returning the deleted document |
| Read + Replace | `findOneAndReplace()` | Find and replace, returning a document |
  -----------------------------------------------------------------------

## 15.1 Quick Operator Revision

### Comparison Operators

  | Operator | Meaning |
|---|---|
| `$eq` | Equal |
| `$ne` | Not equal |
| `$gt` | Greater than |
| `$gte` | Greater than or equal |
| `$lt` | Less than |
| `$lte` | Less than or equal |
| `$in` | Matches any listed value |
| `$nin` | Matches none of the listed values |

### Logical Operators

| Operator | Meaning |
|---|---|
| `$and` | All conditions true |
| `$or` | At least one condition true |
| `$not` | Negates a field condition |
| `$nor` | All listed conditions false |

### Update Operators

| Operator | Meaning |
|---|---|
| `$set` | Assign a value |
| `$inc` | Increment or decrement |
| `$unset` | Remove a field |
| `$push` | Add array element |
| `$pull` | Remove matching array elements |
| `$addToSet` | Add only if not already present |
| `$each` | Apply an array operation to multiple values |

------------------------------------------------------------------------