# 🗃️ MongoDB Hands-On Tutorial (Beginner to Advanced)

This guide walks through MongoDB concepts **from basics to advanced**, with commands you can try directly in a MongoDB shell or online compiler (like OneCompiler).

---

## 🚀 1. Getting Started

### Create / Switch Database

```bash
use studentDB
```

If the database doesn’t exist, MongoDB creates it automatically.

---

## 📦 2. Create & Insert Documents

### Insert a Single Document

```bash
db.students.insertOne({ name: "Chaitanya", age: 18, course: "AI", marks: { math: 95, ai: 92 } })
```

### Insert Multiple Documents

```bash
db.students.insertMany([
  { name: "Aarya", age: 19, course: "ML", marks: { math: 90, ai: 85 } },
  { name: "Raj", age: 20, course: "DS", marks: { math: 88, ai: 80 } },
  { name: "Nisha", age: 18, course: "AI", marks: { math: 97, ai: 94 } }
])
```

---

## 🔍 3. Read / Query Documents

### Find All Documents

```bash
db.students.find()
```

### Find One Document

```bash
db.students.findOne({ name: "Chaitanya" })
```

### Pretty Print

```bash
db.students.find().pretty()
```

### Projection (Show Selected Fields)

```bash
db.students.find({}, { name: 1, course: 1, _id: 0 })
```

---

## ✏️ 4. Update Documents

### Update One

```bash
db.students.updateOne(
  { name: "Raj" },
  { $set: { course: "AI", age: 21 } }
)
```

### Update Many

```bash
db.students.updateMany(
  { course: "AI" },
  { $inc: { "marks.ai": 5 } }
)
```

---

## ❌ 5. Delete Documents

### Delete One

```bash
db.students.deleteOne({ name: "Aarya" })
```

### Delete Many

```bash
db.students.deleteMany({ course: "DS" })
```

---

## ⚙️ 6. Advanced Queries

### Comparison Operators

```bash
db.students.find({ age: { $gt: 18 } })
```

| Operator | Meaning      | Example                            |
| -------- | ------------ | ---------------------------------- |
| `$gt`    | Greater than | `{ age: { $gt: 18 } }`             |
| `$lt`    | Less than    | `{ age: { $lt: 20 } }`             |
| `$eq`    | Equal to     | `{ course: { $eq: 'AI' } }`        |
| `$ne`    | Not equal    | `{ course: { $ne: 'DS' } }`        |
| `$in`    | Matches any  | `{ course: { $in: ['AI','ML'] } }` |

---

## 🔄 7. Sorting & Limiting

### Sort by Marks (Descending)

```bash
db.students.find().sort({ "marks.ai": -1 })
```

### Limit Results

```bash
db.students.find().limit(2)
```

---

## 🧮 8. Aggregation Pipeline

### Average Marks by Course

```bash
db.students.aggregate([
  { $group: { _id: "$course", avgAI: { $avg: "$marks.ai" } } }
])
```

### Filter + Sort

```bash
db.students.aggregate([
  { $match: { course: "AI" } },
  { $sort: { "marks.ai": -1 } }
])
```

---

## 📊 9. Indexing (Performance Optimization)

```bash
db.students.createIndex({ name: 1 })
```

Check existing indexes:

```bash
db.students.getIndexes()
```

---

## 🔐 10. Backup & Restore (CLI Reference)

### Export a Collection

```bash
mongoexport --db studentDB --collection students --out students.json
```

### Import Data

```bash
mongoimport --db studentDB --collection students --file students.json
```

---

## 🧠 11. Key Notes

* **Documents** = JSON-like objects.
* **Collections** = Tables in relational databases.
* **Database** = Group of collections.
* MongoDB is **schema-less**, meaning fields can vary across documents.

---

## ✅ Summary

| Command                        | Purpose                 |
| ------------------------------ | ----------------------- |
| `use dbName`                   | Create/switch database  |
| `insertOne()` / `insertMany()` | Add documents           |
| `find()` / `findOne()`         | Retrieve data           |
| `updateOne()` / `updateMany()` | Modify data             |
| `deleteOne()` / `deleteMany()` | Remove data             |
| `aggregate()`                  | Perform complex queries |
| `createIndex()`                | Improve search speed    |

---

💡 **Tip:** Experiment with these commands in your compiler — MongoDB rewards curiosity! Try mixing filters, sorting, and projections to really understand how it behaves.
