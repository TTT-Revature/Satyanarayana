# Querying in MongoDB – Study Notes

MongoDB queries retrieve, filter, sort and process BSON documents, including nested documents and arrays.

## 1. Sample collection

```javascript
db.students.insertMany([
  {
    _id: 1, name: "Rahul", age: 22, department: "CSE", marks: 85,
    skills: ["Python", "MongoDB", "Java"],
    address: { city: "Hyderabad", state: "Telangana" },
    courses: [
      { name: "Python", score: 90 },
      { name: "MongoDB", score: 85 }
    ]
  },
  {
    _id: 2, name: "Priya", age: 23, department: "ECE", marks: 92,
    skills: ["Java", "SQL", "Python"],
    address: { city: "Chennai", state: "Tamil Nadu" },
    courses: [
      { name: "Java", score: 95 },
      { name: "SQL", score: 88 }
    ]
  },
  {
    _id: 3, name: "Arjun", age: 21, department: "CSE", marks: 76,
    skills: ["HTML", "CSS", "JavaScript"],
    address: { city: "Bengaluru", state: "Karnataka" },
    courses: [
      { name: "HTML", score: 80 },
      { name: "JavaScript", score: 75 }
    ]
  }
]);
```

## 2. Projection of fields

Projection selects only the fields needed from each returned document. It is similar to choosing columns in SQL.

### Include fields

```javascript
db.students.find({}, { name: 1, department: 1 });
```

`_id` is included by default.

### Exclude fields

```javascript
db.students.find({}, { skills: 0 });
```

### Exclude `_id`

```javascript
db.students.find({}, { name: 1, age: 1, _id: 0 });
```

### Project nested fields

```javascript
db.students.find({}, {
  name: 1,
  "address.city": 1,
  _id: 0
});
```

| Inclusion | Exclusion |
|---|---|
| Use `1` to include fields | Use `0` to exclude fields |
| Returns selected fields | Returns all except excluded fields |
| `_id` included by default | `_id` can be excluded |
| Cannot normally mix with exclusion | Cannot normally mix with inclusion |

**Rule:** Inclusion and exclusion generally cannot be mixed in one projection, except that `_id` may be excluded from an inclusion projection.

Projection reduces transferred data, avoids unnecessary fields and helps shape API responses.

## 3. Sorting, limit and skip

### Sorting

`sort()` arranges documents. Use `1` for ascending and `-1` for descending.

```javascript
db.students.find().sort({ age: 1 });       // age ascending
db.students.find().sort({ marks: -1 });    // marks descending

db.students.find().sort({
  department: 1,
  marks: -1
});
```

For multiple sort keys, MongoDB applies the keys in the order specified.

### Limit

`limit()` restricts the maximum number of documents returned.

```javascript
db.students.find().limit(2);

db.students.find()
  .sort({ marks: -1 })
  .limit(3); // top three by marks
```

### Skip

`skip()` skips a specified number of documents in the result set.

```javascript
db.students.find().skip(2);
```

### Pagination

```javascript
const page = 2;
const pageSize = 10;

db.students.find()
  .sort({ _id: 1 })
  .skip((page - 1) * pageSize)
  .limit(pageSize);
```

Page 2 skips 10 records and returns up to 10. Large skip values can be inefficient because MongoDB must advance past skipped results. For large datasets, range-based pagination using an indexed field is often preferable.

## 4. Array queries: `$elemMatch`, `$all`, `$size`

MongoDB can match values inside arrays.

### Direct matching and `$in`

```javascript
// Contains Python
db.students.find({ skills: "Python" });

// Contains Python or Java
db.students.find({
  skills: { $in: ["Python", "Java"] }
});
```

### `$elemMatch`

`$elemMatch` matches a document when at least one array element satisfies all specified conditions.

```javascript
db.students.find({
  courses: {
    $elemMatch: {
      name: "Python",
      score: { $gt: 85 }
    }
  }
});
```

Both conditions must be true for the **same course element**.

For example, this document should not match the above `$elemMatch` query:

```javascript
{
  name: "Kiran",
  courses: [
    { name: "Python", score: 70 },
    { name: "Java", score: 95 }
  ]
}
```

Without `$elemMatch`, separate dotted conditions can be satisfied by different array elements:

```javascript
db.students.find({
  "courses.name": "Python",
  "courses.score": { $gt: 90 }
});
```

### `$all`

`$all` requires every specified value to occur in the array. Additional values are allowed.

```javascript
db.students.find({
  skills: { $all: ["Python", "MongoDB"] }
});
```

### `$size`

`$size` matches arrays with an exact number of elements.

```javascript
db.students.find({
  skills: { $size: 3 }
});
```

`$size` does not directly support ranges such as `$gt` or `$lt`.

| Operator | Purpose |
|---|---|
| `$elemMatch` | Multiple conditions on one array element |
| `$all` | All specified values must occur |
| `$size` | Exact array length |
| `$in` | At least one specified value occurs |

## 5. Querying embedded documents

An embedded document is nested inside another document.

```javascript
{
  name: "Rahul",
  address: {
    city: "Hyderabad",
    state: "Telangana",
    pincode: 500001
  }
}
```

### Dot notation

Use dot notation to query an individual nested field:

```javascript
db.students.find({ "address.city": "Hyderabad" });

db.students.find({
  "address.state": "Telangana",
  age: { $gt: 21 }
});
```

### Exact embedded document matching

```javascript
db.students.find({
  address: {
    city: "Hyderabad",
    state: "Telangana"
  }
});
```

This matches the complete embedded document. Exact equality is sensitive to the document's field values and field order; additional fields can prevent a match.

| Dot notation | Exact document matching |
|---|---|
| Queries selected nested fields | Matches the complete embedded document |
| More flexible | Requires exact structure and values |
| `"address.city": "Hyderabad"` | `address: { city: "Hyderabad", state: "Telangana" }` |

Prefer dot notation when only selected nested fields matter.

## 6. Regular expression and text queries

### `$regex`

Regular expressions search strings using patterns.

```javascript
// Names starting with R
db.students.find({ name: { $regex: "^R" } });

// Names ending in a
db.students.find({ name: { $regex: "a$" } });

// Contains "ra", case-insensitive
db.students.find({
  name: { $regex: "ra", $options: "i" }
});
```

| Symbol | Meaning | Example |
|---|---|---|
| `^` | Start of string | `^A` |
| `$` | End of string | `a$` |
| `.` | Any one character | `R.hul` |
| `*` | Zero or more occurrences | `ab*` |
| `+` | One or more occurrences | `ab+` |
| `[abc]` | One character from set | `[RP]` |
| `\\d` | Digit | `\\d` |
| `\\w` | Word character | `\\w+` |

### Text search

Text search uses a text index and searches indexed string fields.

Create the index:

```javascript
db.students.createIndex({
  name: "text",
  department: "text"
});
```

Search:

```javascript
db.students.find({
  $text: { $search: "Rahul" }
});
```

Other examples:

```javascript
// Search for either term
db.students.find({
  $text: { $search: "Python MongoDB" }
});

// Exact phrase
db.students.find({
  $text: { $search: "\"machine learning\"" }
});

// Exclude a term
db.students.find({
  $text: { $search: "Python -Java" }
});
```

A collection can have only one text index, but that index can cover multiple fields.

| `$regex` | `$text` |
|---|---|
| Pattern-based string search | Word-based text search |
| No text index required | Requires a text index |
| Useful for prefixes, suffixes and patterns | Useful for indexed word search |
| Supports regex syntax | Supports text-search syntax, not arbitrary regex |

A case-sensitive prefix regex can often use a suitable index. Patterns that cannot use an index prefix may be expensive.

## 7. Cursors, batching and iteration

### What is a cursor?

A cursor provides access to documents returned by a query. Results are fetched in batches rather than requiring the client to load every matching document at once.

### Create and iterate a cursor

```javascript
const cursor = db.students.find();

cursor.forEach(function(student) {
  print(student.name);
});
```

### `hasNext()` and `next()`

- `hasNext()` checks whether another result is available.
- `next()` retrieves the next document.

```javascript
const cursor = db.students.find();

while (cursor.hasNext()) {
  const student = cursor.next();
  print(student.name);
}
```

### Convert results to an array

```javascript
const students = db.students.find().toArray();
printjson(students);
```

`toArray()` loads all remaining results into an array. Avoid it for very large result sets if it may consume excessive memory.

### Batching

`batchSize()` specifies a preferred number of documents per batch:

```javascript
const cursor = db.students.find().batchSize(2);

cursor.forEach(function(student) {
  print(student.name);
});
```

The actual batch can be constrained by server and protocol limits.

| Method | Purpose |
|---|---|
| `find()` | Creates a cursor |
| `hasNext()` | Checks for another result |
| `next()` | Retrieves the next document |
| `forEach()` | Processes documents one at a time |
| `toArray()` | Collects remaining results into an array |
| `limit()` | Restricts maximum results |
| `skip()` | Skips results |
| `sort()` | Sorts results |
| `batchSize()` | Sets a preferred batch size |

A cursor is consumed as results are read. Once exhausted or closed, it cannot be used to reread those same results.

## 8. Practical query examples

| Requirement | Query |
|---|---|
| Find CSE students | `db.students.find({ department: "CSE" })` |
| Age greater than 21 | `db.students.find({ age: { $gt: 21 } })` |
| Display only names | `db.students.find({}, { name: 1, _id: 0 })` |
| Sort marks descending | `db.students.find().sort({ marks: -1 })` |
| Top two students | `db.students.find().sort({ marks: -1 }).limit(2)` |
| Has Python skill | `db.students.find({ skills: "Python" })` |
| Has Python and MongoDB | `db.students.find({ skills: { $all: ["Python", "MongoDB"] } })` |
| Exactly three skills | `db.students.find({ skills: { $size: 3 } })` |
| From Hyderabad | `db.students.find({ "address.city": "Hyderabad" })` |
| Name starts with P | `db.students.find({ name: { $regex: "^P" } })` |

## 9. Interview questions and answers

1. **What is projection?** Selecting specific fields from returned documents.
2. **Difference between `limit()` and `skip()`?** `limit()` caps the result count; `skip()` skips a number of results.
3. **What is `$elemMatch`?** Matches when one array element satisfies all specified conditions.
4. **Difference between `$all` and `$in`?** `$all` requires every listed value; `$in` requires at least one.
5. **What is `$size`?** Matches an exact array length.
6. **What is dot notation?** Accesses nested fields, for example `"address.city"`.
7. **Difference between `$regex` and `$text`?** `$regex` uses patterns; `$text` searches indexed text terms.
8. **Does `$text` require an index?** Yes, a text index must exist.
9. **What is a cursor?** An object that provides incremental access to query results.
10. **Difference between `toArray()` and `forEach()`?** `toArray()` collects results into an array; `forEach()` processes each result.

## 10. Practice questions

Using the sample `students` collection, write queries to:

1. Find students with marks greater than 80 and display only their names.
2. Find the top two students based on marks.
3. Find students who have both Python and MongoDB skills.
4. Find students who scored above 80 in Python.
5. Find students from Chennai.
6. Find students whose names start with A.

### Solutions

```javascript
// 1. Marks greater than 80; names only
db.students.find(
  { marks: { $gt: 80 } },
  { name: 1, _id: 0 }
);

// 2. Top two students
db.students.find()
  .sort({ marks: -1 })
  .limit(2);

// 3. Both Python and MongoDB
db.students.find({
  skills: { $all: ["Python", "MongoDB"] }
});

// 4. Python score greater than 80
db.students.find({
  courses: {
    $elemMatch: {
      name: "Python",
      score: { $gt: 80 }
    }
  }
});

// 5. Students from Chennai
db.students.find({ "address.city": "Chennai" });

// 6. Names starting with A
db.students.find({ name: { $regex: "^A" } });
```

## 11. Quick revision

| Concept | Syntax |
|---|---|
| Projection | `find({}, { name: 1 })` |
| Exclude field | `find({}, { age: 0 })` |
| Ascending sort | `sort({ age: 1 })` |
| Descending sort | `sort({ age: -1 })` |
| Limit | `limit(5)` |
| Skip | `skip(10)` |
| Same-element array conditions | `$elemMatch` |
| Require all array values | `$all` |
| Exact array length | `$size` |
| Nested field | `"address.city"` |
| Pattern search | `$regex` |
| Text search | `$text` |
| Cursor iteration | `forEach()` |
| Fetch next result | `next()` |
| Convert to array | `toArray()` |
| Preferred batch size | `batchSize()` |

**Recommended sequence:** Practice projection, sorting, limit and skip first; then array and embedded-document queries; finally regex, text search and cursor iteration.
