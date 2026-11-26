# Advanced Database (MongoDB) — Case-Study Exam Playbook

**Coverage:** Unit 2 — MongoDB Fundamentals and Data Modeling; Unit 3 — Advanced MongoDB Operations and Performance  
**Primary practical style:** the uploaded *Hospital Management and Patient Healthcare Information System Using MongoDB* case study  
**Shell assumed:** `mongosh` (MongoDB Shell), not SQL and not application-driver syntax

> **How to use this tonight:** First learn the reusable execution order in Section 1. Then run/understand the HospitalDB starter script and query patterns. Finally revise the aggregation templates, advanced features, and viva bank. In the exam, adapt collection names and field names to the exact case study rather than blindly pasting a template.

---

## 0. What the uploaded case study actually asks

The supplied three-page hospital case study defines database `HospitalDB` and these collections:

| Collection | Purpose |
|---|---|
| `patients` | Patient personal and contact details |
| `doctors` | Doctor profiles and specializations |
| `appointments` | Patient appointments |
| `medical_records` | Diagnosis and treatment history |
| `prescriptions` | Medicines prescribed |
| `billing` | Payments and invoices |
| `departments` | Hospital departments |

Its sample fields include `patient_id`, `name`, `age`, `gender`, `city`, `contact`, `medical_history`, `registered_date`; doctor fields `doctor_id`, `specialization`, `experience`, `consultation_fee`, `department`; and appointment fields `appointment_id`, `patient_id`, `doctor_id`, `appointment_date`, `status`, `consultation_fee`.

### Original 33 tasks — keep this checklist intact

| Part | Tasks in the uploaded case study |
|---|---|
| A — Basic CRUD | Create `HospitalDB` and collections; insert at least 10 patients; insert doctors of different specializations; update patient contact; delete cancelled appointments; retrieve Delhi patients; age greater than 40; doctors with experience greater than 10 years. |
| B — Advanced querying | Diabetes patients; appointments within a date range; doctor fee between ₹500 and ₹1,000; use `$in`, `$nin`, `$and`, `$or`, `$not`; regular-expression search; patients with multiple medical conditions using array operators. |
| C — Aggregation | Patients per city; appointments per doctor; department revenue; average fee per specialization; most frequent diagnosis; top five doctors by completed appointments. |
| D — Indexing/performance | Index `patient_id`; compound index on `doctor_id` + `appointment_date`; `explain("executionStats")`; compare `COLLSCAN` and `IXSCAN`; find and optimize slow queries; covered query for patient information. |
| E — Advanced concepts | Text index for medical records; `$lookup` patients + appointments; transaction for appointment booking + payment; replica set configuration and primary-secondary replication; explain sharding for large records; schema validation for patients; change stream for new appointment registrations. |
| Extension | Dashboard: total patients, daily/monthly appointments, department revenue, doctor appointment statistics, common conditions, pending/completed appointments. Suggested stack: MongoDB + Flask/Node.js + React. |

**Important:** The uploaded sample explicitly names these 33 practical tasks. The additional patterns below are preparation for equivalent questions using the other topics and mini-projects in your syllabus; they are not claims that the sample itself asks every extension.

---

# 1. A reliable method for any case-study question

When the examiner gives an unfamiliar case study, do not start writing random queries. Follow this order.

1. **Extract entities:** identify nouns such as Patient, Doctor, Appointment, Product, Order, Book, Member, Sensor, Post, User.
2. **Extract operations:** identify verbs such as register, book, cancel, pay, borrow, return, record, search, calculate, monitor.
3. **Choose collections:** usually one collection per major entity or independently queried record type.
4. **Choose fields and relationships:** decide what belongs inside one document and what should be stored as a reference.
5. **Create database/collections and insert sample data:** insert enough documents to demonstrate every required query.
6. **Implement CRUD:** insert, find, update, delete.
7. **Implement filters:** comparison, logical, array, regex, nested-field, date-range operators.
8. **Implement analytics:** aggregation pipeline with `$match`, `$unwind` if arrays need flattening, `$group`, `$sort`, `$project`, `$limit`, `$lookup` where required.
9. **Add indexes:** based on the query patterns the case study actually uses.
10. **Demonstrate advanced requirements:** text search, transaction, validation, replica set/sharding explanation or setup, change stream, backup/restore.
11. **Verify:** `find()`, `countDocuments()`, `getIndexes()`, `explain("executionStats")`, `rs.status()` as appropriate.
12. **Explain the design:** why embed/reference, why the chosen index, why a transaction is necessary, and what is being measured.

### Universal answer skeleton

```javascript
// 1. Database
use CaseStudyDB

// 2. Collections (use names from the question)
db.createCollection("entity1")
db.createCollection("entity2")

// 3. Insert sample documents
db.entity1.insertMany([
  { _id: "E101", name: "Sample A", status: "Active", createdAt: new Date() },
  { _id: "E102", name: "Sample B", status: "Pending", createdAt: new Date() }
])

// 4. CRUD
db.entity1.find({ status: "Active" })
db.entity1.updateOne({ _id: "E101" }, { $set: { status: "Completed" } })
db.entity1.deleteOne({ _id: "E102" })

// 5. Analytics
db.entity1.aggregate([
  { $match: { status: "Completed" } },
  { $group: { _id: "$category", total: { $sum: 1 } } },
  { $sort: { total: -1 } }
])

// 6. Index and verify
db.entity1.createIndex({ status: 1 })
db.entity1.find({ status: "Completed" }).explain("executionStats")
```

**Adapt the names and types.** This is a scaffold, not a complete answer for every case study. For example, if the question needs a date range, store BSON Dates, not date-looking strings.

---

# 2. Unit 2 — MongoDB fundamentals

## 2.1 NoSQL and MongoDB

### What is NoSQL?
NoSQL means “Not Only SQL.” It describes database systems that are not based solely on the traditional relational table model. They are often designed for flexible data structures, distributed workloads, horizontal scaling, and application-specific access patterns.

### Main NoSQL categories

| Category | Data model | Typical use |
|---|---|---|
| Key-value | Key → value | Cache, sessions, simple lookups |
| Document | JSON-like documents | Product catalogs, user profiles, content, flexible records |
| Wide-column | Column families | High-volume distributed data |
| Graph | Nodes and edges | Social relationships, recommendation networks |

MongoDB is primarily a **document database**. A database contains collections; a collection contains BSON documents. Documents can have nested objects and arrays, and documents in one collection do not have to share exactly identical fields.

### Relational database vs MongoDB

| Relational model | MongoDB document model |
|---|---|
| Table | Collection |
| Row | Document |
| Column | Field |
| Primary key | `_id` (unique for each document) |
| Join | Often embed data; `$lookup` can join collections in aggregation |
| Fixed schema usually enforced by table definition | Flexible schema; optional collection validation can enforce rules |
| Normalize related data into tables | Choose embedding, references, or a hybrid according to access patterns |

**Advantages:** flexible document shape, natural representation of nested data, horizontal scaling through sharding, replication for availability, rich query/aggregation features, and single-document atomic writes.

**Trade-offs:** duplicated data may need coordinated updates; references can require extra queries or `$lookup`; indexes consume disk and memory and add write work; poor shard-key or schema design can cause bottlenecks; multi-document transactions have overhead.

### When MongoDB is a good fit
- Records have variable or evolving attributes.
- The application commonly retrieves a parent and its related details together.
- Data naturally contains nested objects or arrays.
- The system needs distributed scaling and high availability.

### When to think carefully
- The workload is dominated by complex relational joins and constraints.
- Strong cross-entity consistency is required for many operations.
- The application has unbounded arrays or documents that grow continuously.
- The workload has not been measured and indexes/shard keys are being guessed.

## 2.2 MongoDB architecture — exam explanation

- **`mongod`:** the database server process. It stores and manages data, executes queries, maintains indexes, and handles replication when configured as a replica-set member.
- **`mongosh`:** interactive shell/client used to connect to MongoDB and issue commands. It is not the database server.
- **Driver:** application library (for example, Node.js or Python driver) used by an application to communicate with MongoDB.
- **`mongos`:** query router in a sharded cluster. Applications connect to `mongos`, which routes operations to the appropriate shard(s).
- **Config servers:** store metadata for a sharded cluster, including information used to route operations and track chunks.
- **Replica set:** multiple `mongod` members maintaining the same data set; one primary normally accepts writes and secondaries replicate the primary's operations.
- **Shard:** a partition of data in a sharded cluster. A shard is commonly deployed as a replica set for availability.
- **Storage engine:** handles persistence and storage-level operations. WiredTiger is the standard default storage engine in normal modern deployments.

### Conceptual request path

```text
Application (Node/Python/etc.)
          |
          | MongoDB Driver / connection URI
          v
   mongod (standalone or replica-set member)
          |
          +---- data files / indexes / journal

For a sharded deployment:
Application -> mongos -> relevant shard(s)
                         |
                         +-> config-server metadata helps routing

For replication:
Primary mongod -> operation log (oplog) -> secondary mongod members
```

### MongoDB components often confused in viva
- `mongosh` is a shell; `mongod` is the database server; `mongos` is the sharded-cluster router.
- A replica set provides redundancy/high availability; sharding distributes data for horizontal scale. These solve different problems.
- A sharded cluster still uses replica sets for its shards in a typical production design.

## 2.3 Installation and environment commands

Exact installation steps depend on operating system and release. In a lab, use the already-installed MongoDB server and `mongosh` supplied by the instructor. On a local machine, install MongoDB Community Server and MongoDB Shell from the official MongoDB installation pages.

### Useful shell commands

```javascript
// Connect from terminal (not inside mongosh)
// mongosh "mongodb://localhost:27017"

// In mongosh:
show dbs                 // list databases with stored data
show collections        // list collections in current database
db                      // show current database
use HospitalDB          // switch database (created on first stored write)
db.getName()            // current database name
db.stats()              // database statistics
db.serverStatus()       // server status (permissions may be required)
db.getMongo()           // connection object
```

MongoDB can create a database/collection implicitly when data is first written. `use HospitalDB` switches the current context; it does not by itself persist an empty database.

### Create, inspect, rename, and drop

```javascript
db.createCollection("patients")
db.getCollectionNames()
db.getCollectionInfos()
db.patients.renameCollection("patient_archive")
db.patient_archive.drop()
```

`drop()` permanently removes a collection. Do not run destructive commands against a real database unless intended.

## 2.4 BSON and document structure

**BSON** means Binary JSON. It is a binary-encoded document format used by MongoDB. It supports JSON-like objects plus additional types.

Example:

```javascript
{
  _id: ObjectId("65a100000000000000000001"),
  patient_id: "P101",
  name: "Rahul Sharma",
  age: NumberInt(35),
  active: true,
  registered_date: ISODate("2026-01-10T00:00:00Z"),
  balance: Decimal128("1250.50"),
  address: { city: "Delhi", pin: "110092" },
  medical_history: ["Diabetes", "Hypertension"]
}
```

### Important BSON types

| Type | Example | Use |
|---|---|---|
| String | `"Delhi"` | Text |
| Int / Long / Double | `NumberInt(35)`, `NumberLong(9000)`, `12.5` | Numbers |
| Decimal128 | `Decimal128("125.50")` | Exact decimal/currency representation |
| Boolean | `true` | Flags |
| Object | `{ city: "Delhi" }` | Nested record |
| Array | `["A", "B"]` | Repeating values |
| ObjectId | `ObjectId()` | Common generated `_id` value |
| Date | `ISODate("2026-11-20T00:00:00Z")` | Date/time |
| Null | `null` | Explicit empty value |
| Binary | `BinData(...)` | Binary payloads |

### `_id` and ObjectId
- Every MongoDB document has a unique `_id` field in its collection.
- If omitted, MongoDB normally generates an `ObjectId`.
- A domain key such as `patient_id: "P101"` is not automatically unique. Create a unique index if it must be unique.
- Keep the domain identifier and MongoDB `_id` conceptually distinct unless the design deliberately uses the domain key as `_id`.

### Nested documents and dot notation

```javascript
// Document
{ name: "Asha", address: { city: "Delhi", pin: "110092" } }

// Filter using dot notation
db.people.find({ "address.city": "Delhi" })

// Projection using dot notation
db.people.find({}, { name: 1, "address.city": 1, _id: 0 })

// Update nested value
db.people.updateOne(
  { name: "Asha" },
  { $set: { "address.pin": "110093" } }
)
```

## 2.5 Database and collection starter — HospitalDB

This base model follows the uploaded case study and adds practical fields needed for joins, payments, and analytics. Field names below are deliberately consistent across every query in this playbook.

### Suggested document designs

```javascript
// patients
{
  patient_id: "P101",
  name: "Rahul Sharma",
  age: 35,
  gender: "Male",
  city: "Delhi",
  contact: "9876543210",
  medical_history: ["Diabetes", "Hypertension"],
  address: { line: "Sector 5", city: "Delhi", pin: "110092" },
  registered_date: ISODate("2026-01-10T00:00:00Z")
}

// doctors
{
  doctor_id: "D101",
  name: "Dr. Amit Verma",
  specialization: "Cardiology",
  experience: 12,
  consultation_fee: 800,
  department: "Cardiology"
}

// appointments
{
  appointment_id: "A101",
  patient_id: "P101",
  doctor_id: "D101",
  appointment_date: ISODate("2026-11-20T10:00:00Z"),
  status: "Completed",
  consultation_fee: 800
}

// medical_records
{
  record_id: "MR101",
  patient_id: "P101",
  doctor_id: "D101",
  appointment_id: "A101",
  diagnosis: "Hypertension",
  symptoms: ["Headache", "Dizziness"],
  treatment: "Lifestyle advice",
  vitals: { blood_pressure: "140/90", temperature: 98.6 },
  diagnosis_date: ISODate("2026-11-20T00:00:00Z")
}

// prescriptions
{
  prescription_id: "PR101",
  patient_id: "P101",
  doctor_id: "D101",
  appointment_id: "A101",
  medicines: [
    { name: "Medicine A", dosage: "1 tablet", frequency: "Once daily", days: 5 }
  ],
  issued_date: ISODate("2026-11-20T00:00:00Z")
}

// billing
{
  invoice_id: "B101",
  appointment_id: "A101",
  patient_id: "P101",
  doctor_id: "D101",
  department: "Cardiology",
  amount: 800,
  payment_status: "Paid",
  payment_date: ISODate("2026-11-20T00:30:00Z")
}

// departments
{ dept_id: "DEP01", name: "Cardiology", location: "Block A" }
```

### Copy-ready starter database and sample data

Use this as a reusable lab base. The data is small but covers the common filters and reports in the case study. If the exam gives a different scenario, change the database, collection, field names, and values.

```javascript
use HospitalDB

// Collection creation (collections may also be created on first insert)
db.createCollection("patients")
db.createCollection("doctors")
db.createCollection("appointments")
db.createCollection("medical_records")
db.createCollection("prescriptions")
db.createCollection("billing")
db.createCollection("departments")

// 10 patients
db.patients.insertMany([
  { patient_id: "P101", name: "Rahul Sharma", age: 35, gender: "Male", city: "Delhi", contact: "9876543210", medical_history: ["Diabetes", "Hypertension"], registered_date: ISODate("2026-01-10") },
  { patient_id: "P102", name: "Priya Singh", age: 46, gender: "Female", city: "Noida", contact: "9876543211", medical_history: ["Asthma"], registered_date: ISODate("2026-02-15") },
  { patient_id: "P103", name: "Aman Gupta", age: 52, gender: "Male", city: "Delhi", contact: "9876543212", medical_history: ["Diabetes", "Heart Disease"], registered_date: ISODate("2026-03-02") },
  { patient_id: "P104", name: "Neha Verma", age: 28, gender: "Female", city: "Ghaziabad", contact: "9876543213", medical_history: ["Migraine"], registered_date: ISODate("2026-03-18") },
  { patient_id: "P105", name: "Karan Mehta", age: 41, gender: "Male", city: "Delhi", contact: "9876543214", medical_history: ["Hypertension"], registered_date: ISODate("2026-04-11") },
  { patient_id: "P106", name: "Sara Khan", age: 31, gender: "Female", city: "Faridabad", contact: "9876543215", medical_history: ["Asthma", "Allergy"], registered_date: ISODate("2026-04-25") },
  { patient_id: "P107", name: "Rohit Das", age: 63, gender: "Male", city: "Noida", contact: "9876543216", medical_history: ["Diabetes"], registered_date: ISODate("2026-05-05") },
  { patient_id: "P108", name: "Isha Patel", age: 24, gender: "Female", city: "Delhi", contact: "9876543217", medical_history: ["None"], registered_date: ISODate("2026-06-09") },
  { patient_id: "P109", name: "Vikram Joshi", age: 48, gender: "Male", city: "Jaipur", contact: "9876543218", medical_history: ["Heart Disease"], registered_date: ISODate("2026-07-13") },
  { patient_id: "P110", name: "Ananya Roy", age: 55, gender: "Female", city: "Delhi", contact: "9876543219", medical_history: ["Diabetes", "Hypertension"], registered_date: ISODate("2026-08-20") }
])

// Doctors
db.doctors.insertMany([
  { doctor_id: "D101", name: "Dr. Amit Verma", specialization: "Cardiology", experience: 12, consultation_fee: 800, department: "Cardiology" },
  { doctor_id: "D102", name: "Dr. Meera Rao", specialization: "Neurology", experience: 9, consultation_fee: 1000, department: "Neurology" },
  { doctor_id: "D103", name: "Dr. Kabir Khan", specialization: "General Medicine", experience: 15, consultation_fee: 500, department: "General Medicine" },
  { doctor_id: "D104", name: "Dr. Nidhi Sood", specialization: "Dermatology", experience: 7, consultation_fee: 700, department: "Dermatology" },
  { doctor_id: "D105", name: "Dr. Arjun Das", specialization: "Cardiology", experience: 18, consultation_fee: 1200, department: "Cardiology" }
])

// Appointments
db.appointments.insertMany([
  { appointment_id: "A101", patient_id: "P101", doctor_id: "D101", appointment_date: ISODate("2026-11-20T10:00:00Z"), status: "Completed", consultation_fee: 800 },
  { appointment_id: "A102", patient_id: "P102", doctor_id: "D102", appointment_date: ISODate("2026-11-20T11:00:00Z"), status: "Completed", consultation_fee: 1000 },
  { appointment_id: "A103", patient_id: "P103", doctor_id: "D101", appointment_date: ISODate("2026-11-21T09:00:00Z"), status: "Pending", consultation_fee: 800 },
  { appointment_id: "A104", patient_id: "P104", doctor_id: "D104", appointment_date: ISODate("2026-11-21T12:00:00Z"), status: "Cancelled", consultation_fee: 700 },
  { appointment_id: "A105", patient_id: "P105", doctor_id: "D103", appointment_date: ISODate("2026-11-22T10:30:00Z"), status: "Completed", consultation_fee: 500 },
  { appointment_id: "A106", patient_id: "P106", doctor_id: "D102", appointment_date: ISODate("2026-11-23T14:00:00Z"), status: "Pending", consultation_fee: 1000 },
  { appointment_id: "A107", patient_id: "P107", doctor_id: "D103", appointment_date: ISODate("2026-11-24T09:30:00Z"), status: "Completed", consultation_fee: 500 },
  { appointment_id: "A108", patient_id: "P108", doctor_id: "D104", appointment_date: ISODate("2026-11-24T15:00:00Z"), status: "Cancelled", consultation_fee: 700 },
  { appointment_id: "A109", patient_id: "P109", doctor_id: "D105", appointment_date: ISODate("2026-11-25T10:00:00Z"), status: "Completed", consultation_fee: 1200 },
  { appointment_id: "A110", patient_id: "P110", doctor_id: "D101", appointment_date: ISODate("2026-11-25T11:00:00Z"), status: "Completed", consultation_fee: 800 }
])

// Medical records
db.medical_records.insertMany([
  { record_id: "MR101", patient_id: "P101", doctor_id: "D101", appointment_id: "A101", diagnosis: "Hypertension", symptoms: ["Headache", "Dizziness"], treatment: "Lifestyle advice", diagnosis_date: ISODate("2026-11-20") },
  { record_id: "MR102", patient_id: "P101", doctor_id: "D101", appointment_id: "A101", diagnosis: "Diabetes", symptoms: ["Fatigue"], treatment: "Diet plan", diagnosis_date: ISODate("2026-11-20") },
  { record_id: "MR103", patient_id: "P102", doctor_id: "D102", appointment_id: "A102", diagnosis: "Asthma", symptoms: ["Wheezing"], treatment: "Inhaler", diagnosis_date: ISODate("2026-11-20") },
  { record_id: "MR104", patient_id: "P103", doctor_id: "D101", appointment_id: "A103", diagnosis: "Diabetes", symptoms: ["Thirst", "Fatigue"], treatment: "Review required", diagnosis_date: ISODate("2026-11-21") },
  { record_id: "MR105", patient_id: "P105", doctor_id: "D103", appointment_id: "A105", diagnosis: "Hypertension", symptoms: ["Headache"], treatment: "Medication review", diagnosis_date: ISODate("2026-11-22") },
  { record_id: "MR106", patient_id: "P107", doctor_id: "D103", appointment_id: "A107", diagnosis: "Diabetes", symptoms: ["Fatigue"], treatment: "Follow-up", diagnosis_date: ISODate("2026-11-24") },
  { record_id: "MR107", patient_id: "P109", doctor_id: "D105", appointment_id: "A109", diagnosis: "Heart Disease", symptoms: ["Chest discomfort"], treatment: "Further tests", diagnosis_date: ISODate("2026-11-25") },
  { record_id: "MR108", patient_id: "P110", doctor_id: "D101", appointment_id: "A110", diagnosis: "Diabetes", symptoms: ["Fatigue"], treatment: "Follow-up", diagnosis_date: ISODate("2026-11-25") }
])

// Prescriptions
db.prescriptions.insertMany([
  { prescription_id: "PR101", patient_id: "P101", doctor_id: "D101", appointment_id: "A101", medicines: [{ name: "Medicine A", dosage: "1 tablet", frequency: "Once daily", days: 5 }, { name: "Medicine B", dosage: "1 tablet", frequency: "Twice daily", days: 3 }], issued_date: ISODate("2026-11-20") },
  { prescription_id: "PR102", patient_id: "P102", doctor_id: "D102", appointment_id: "A102", medicines: [{ name: "Medicine C", dosage: "1 puff", frequency: "As needed", days: 7 }], issued_date: ISODate("2026-11-20") }
])

// Billing
db.billing.insertMany([
  { invoice_id: "B101", appointment_id: "A101", patient_id: "P101", doctor_id: "D101", department: "Cardiology", amount: 800, payment_status: "Paid", payment_date: ISODate("2026-11-20T10:30:00Z") },
  { invoice_id: "B102", appointment_id: "A102", patient_id: "P102", doctor_id: "D102", department: "Neurology", amount: 1000, payment_status: "Paid", payment_date: ISODate("2026-11-20T11:30:00Z") },
  { invoice_id: "B103", appointment_id: "A105", patient_id: "P105", doctor_id: "D103", department: "General Medicine", amount: 500, payment_status: "Paid", payment_date: ISODate("2026-11-22T11:00:00Z") },
  { invoice_id: "B104", appointment_id: "A109", patient_id: "P109", doctor_id: "D105", department: "Cardiology", amount: 1200, payment_status: "Pending", payment_date: null },
  { invoice_id: "B105", appointment_id: "A110", patient_id: "P110", doctor_id: "D101", department: "Cardiology", amount: 800, payment_status: "Paid", payment_date: ISODate("2026-11-25T11:30:00Z") }
])

db.departments.insertMany([
  { dept_id: "DEP01", name: "Cardiology", location: "Block A" },
  { dept_id: "DEP02", name: "Neurology", location: "Block B" },
  { dept_id: "DEP03", name: "General Medicine", location: "Block C" },
  { dept_id: "DEP04", name: "Dermatology", location: "Block D" }
])

// Verify counts
db.patients.countDocuments()
db.doctors.countDocuments()
db.appointments.countDocuments()
```

**Re-running warning:** `insertMany()` adds another copy unless you clear the collection or use deterministic upserts. Do not blindly rerun the seed block in a populated database.

## 2.6 CRUD operations — ready templates

CRUD = Create, Read, Update, Delete.

### Create / Insert

```javascript
// One document
db.patients.insertOne({
  patient_id: "P111",
  name: "Riya Sen",
  age: 29,
  gender: "Female",
  city: "Delhi",
  contact: "9000000011",
  medical_history: ["Asthma"],
  registered_date: new Date()
})

// Multiple documents
db.patients.insertMany([
  { patient_id: "P112", name: "Mohan Lal", age: 44, city: "Noida", medical_history: ["Diabetes"] },
  { patient_id: "P113", name: "Tara Das", age: 26, city: "Delhi", medical_history: [] }
])
```

### Read / Find

```javascript
// All documents
db.patients.find()

// One document
db.patients.findOne({ patient_id: "P101" })

// Filter
db.patients.find({ city: "Delhi" })

// Count
db.patients.countDocuments({ city: "Delhi" })

// Distinct values
db.patients.distinct("city")
```

### Update

```javascript
// Update one field
db.patients.updateOne(
  { patient_id: "P101" },
  { $set: { contact: "9999999999" } }
)

// Update matching documents
db.patients.updateMany(
  { city: "Delhi" },
  { $set: { region: "NCR" } }
)

// Increment a numeric field
db.doctors.updateOne(
  { doctor_id: "D101" },
  { $inc: { experience: 1 } }
)

// Add an item to an array (can add duplicate)
db.patients.updateOne(
  { patient_id: "P101" },
  { $push: { medical_history: "Migraine" } }
)

// Add only if not already present
db.patients.updateOne(
  { patient_id: "P101" },
  { $addToSet: { medical_history: "Diabetes" } }
)

// Remove a value from array
db.patients.updateOne(
  { patient_id: "P101" },
  { $pull: { medical_history: "Migraine" } }
)

// Upsert: update if matched, otherwise insert
db.patients.updateOne(
  { patient_id: "P114" },
  { $set: { name: "Dev Kumar", age: 38, city: "Delhi" } },
  { upsert: true }
)
```

### Delete

```javascript
// Delete one matching document
db.appointments.deleteOne({ appointment_id: "A104" })

// Delete all cancelled appointments
db.appointments.deleteMany({ status: "Cancelled" })

// Delete a collection (all documents and indexes)
db.temporary.drop()
```

**Safety rule:** before `updateMany()` or `deleteMany()`, run the exact filter with `find()` or `countDocuments()` to confirm which records will be affected.

### Update operators worth memorizing

| Operator | Meaning | Example |
|---|---|---|
| `$set` | Set/replace field value | `{ $set: { city: "Delhi" } }` |
| `$unset` | Remove field | `{ $unset: { temp: "" } }` |
| `$inc` | Increment/decrement number | `{ $inc: { stock: -1 } }` |
| `$mul` | Multiply number | `{ $mul: { price: 1.1 } }` |
| `$min` / `$max` | Update only if new value is lower/higher | `{ $max: { score: 90 } }` |
| `$rename` | Rename field | `{ $rename: { oldName: "newName" } }` |
| `$push` | Append to array | `{ $push: { tags: "new" } }` |
| `$addToSet` | Add unique array member | `{ $addToSet: { tags: "new" } }` |
| `$pull` | Remove matching array member | `{ $pull: { tags: "old" } }` |
| `$pop` | Remove first/last array item | `{ $pop: { tags: 1 } }` |
| `$currentDate` | Set current date/time | `{ $currentDate: { updatedAt: true } }` |

## 2.7 Query operators — filter patterns

### Comparison operators

| Operator | Meaning | Example |
|---|---|---|
| `$eq` | Equal | `{ age: { $eq: 35 } }` |
| `$ne` | Not equal | `{ status: { $ne: "Cancelled" } }` |
| `$gt` | Greater than | `{ age: { $gt: 40 } }` |
| `$gte` | Greater than or equal | `{ age: { $gte: 40 } }` |
| `$lt` | Less than | `{ age: { $lt: 30 } }` |
| `$lte` | Less than or equal | `{ age: { $lte: 30 } }` |
| `$in` | Matches any listed value | `{ city: { $in: ["Delhi", "Noida"] } }` |
| `$nin` | Matches none of listed values | `{ status: { $nin: ["Cancelled", "Pending"] } }` |

```javascript
// Patients aged above 40
db.patients.find({ age: { $gt: 40 } })

// Doctors charging between 500 and 1000 inclusive
db.doctors.find({ consultation_fee: { $gte: 500, $lte: 1000 } })

// Doctors in selected specializations
db.doctors.find({ specialization: { $in: ["Cardiology", "Neurology"] } })

// Appointments not in cancelled/pending state
db.appointments.find({ status: { $nin: ["Cancelled", "Pending"] } })
```

### Logical operators

```javascript
// Explicit AND
db.patients.find({
  $and: [ { age: { $gt: 40 } }, { city: "Delhi" } ]
})

// OR
db.patients.find({
  $or: [ { city: "Delhi" }, { city: "Noida" } ]
})

// NOR: none of the clauses may match
db.patients.find({
  $nor: [ { city: "Delhi" }, { age: { $lt: 18 } } ]
})

// NOT around a field predicate
db.patients.find({ age: { $not: { $gt: 40 } } })
```

MongoDB implicitly ANDs separate fields in a query, so `{ age: { $gt: 40 }, city: "Delhi" }` is already an AND query. `$and` is useful for explicit or complex conditions. `$not` is a field-level operator and should be used with a field predicate. `$nin` can also match documents where the field is missing; add `$exists: true` when missing values must be excluded.

### Existence and type checks

```javascript
db.patients.find({ contact: { $exists: true } })
db.patients.find({ age: { $type: "int" } })
db.patients.find({ email: { $exists: false } })
```

### Regular expressions

```javascript
// Name begins with R, case-insensitive
db.patients.find({ name: { $regex: "^R", $options: "i" } })

// Name contains 'sh'
db.patients.find({ name: { $regex: "sh", $options: "i" } })

// Name ends in 'a'
db.patients.find({ name: { $regex: "a$", $options: "i" } })
```

Anchored prefix regexes can be more index-friendly than unanchored substring searches, depending on the expression and index. Do not claim every regex uses an index.

### Date range queries

Use BSON Date values and half-open ranges (`$gte` start, `$lt` next-day/next-period boundary) to avoid boundary mistakes.

```javascript
// Appointments from Nov 20 through Nov 24, 2026 inclusive
db.appointments.find({
  appointment_date: {
    $gte: ISODate("2026-11-20T00:00:00Z"),
    $lt: ISODate("2026-11-25T00:00:00Z")
  }
})
```

### Array queries

```javascript
// Array contains one value
db.patients.find({ medical_history: "Diabetes" })

// Contains at least one of the listed values
db.patients.find({ medical_history: { $in: ["Diabetes", "Asthma"] } })

// Must contain all listed values
db.patients.find({ medical_history: { $all: ["Diabetes", "Hypertension"] } })

// Array has exactly two elements
db.patients.find({ medical_history: { $size: 2 } })

// At least one element of an array of objects meets conditions
// Example: medicines is an array of embedded documents
db.prescriptions.find({
  medicines: { $elemMatch: { name: "Medicine A", days: { $gte: 5 } } }
})
```

**Important distinction:** `$all` checks that all requested values occur somewhere in the array. `$elemMatch` ensures one same embedded array element satisfies all conditions. Without `$elemMatch`, separate conditions can match different array elements.

### Query an array of embedded documents

```javascript
// Find a prescription containing a medicine with days >= 5
db.prescriptions.find({
  medicines: { $elemMatch: { days: { $gte: 5 } } }
})

// Dot notation can query a nested field
db.prescriptions.find({ "medicines.name": "Medicine A" })
```

## 2.8 Projection, sort, limit, skip, and cursors

### Projection
Projection controls which fields are returned.

```javascript
// Include selected fields; exclude _id explicitly
db.patients.find(
  { city: "Delhi" },
  { _id: 0, patient_id: 1, name: 1, age: 1 }
)

// Exclusion projection
db.patients.find({}, { contact: 0, medical_history: 0 })
```

Normally, inclusion and exclusion cannot be mixed in one projection, except `_id` can be excluded in an inclusion projection.

### Sorting and limiting

```javascript
// Ascending age
db.patients.find().sort({ age: 1 })

// Highest consultation fee first
db.doctors.find().sort({ consultation_fee: -1 })

// Top 3 highest-fee doctors
db.doctors.find().sort({ consultation_fee: -1 }).limit(3)

// Pagination: page 2, 5 records per page
db.patients.find().sort({ patient_id: 1 }).skip(5).limit(5)
```

`1` means ascending and `-1` means descending. Use a stable sort key (often a unique key as a tie-breaker) for reliable pagination. Large `skip()` values can become inefficient; range/keyset pagination is often preferable at scale.

### Cursor handling
`find()` returns a cursor, not an eagerly materialized array in the normal shell API. The cursor fetches batches as needed.

```javascript
const cursor = db.patients.find({ city: "Delhi" }).sort({ age: -1 })

cursor.hasNext()       // is another document available?
cursor.next()          // read next document

// Convert cursor results to an array (avoid for huge result sets)
db.patients.find({ city: "Delhi" }).toArray()

// Iterate in the shell
db.patients.find({ city: "Delhi" }).forEach(doc => printjson(doc))

// Set desired batch size
db.patients.find().batchSize(100)
```

**Viva point:** use cursor iteration for large result sets rather than converting all records to an array, because materializing huge results consumes client memory.

## 2.9 Schema design — embedding vs referencing

MongoDB modeling should start from **how the application reads and writes data**, not from mechanically converting each SQL table into a collection.

### Embedding
Store related information inside the same document.

```javascript
{
  order_id: "O101",
  customer_id: "C101",
  order_date: ISODate("2026-11-20"),
  items: [
    { product_id: "PR01", name: "Keyboard", quantity: 1, unit_price: 1200 },
    { product_id: "PR02", name: "Mouse", quantity: 2, unit_price: 500 }
  ],
  shipping_address: { city: "Delhi", pin: "110092" }
}
```

**Benefits:** one read can fetch parent and embedded details; a single-document write is atomic; fewer joins; natural fit for bounded child data queried with the parent.

**Risks:** duplicated values can become stale; document can grow; arrays that grow without limit can make the document large and updates expensive.

### Referencing
Store a key pointing to another document/collection.

```javascript
// appointment
{ appointment_id: "A101", patient_id: "P101", doctor_id: "D101" }

// patient
{ patient_id: "P101", name: "Rahul Sharma" }

// doctor
{ doctor_id: "D101", name: "Dr. Amit Verma" }
```

**Benefits:** less duplication; independently queried/updated entities; works for high-cardinality or unbounded relationships.

**Costs:** application may need multiple queries or aggregation `$lookup` to fetch related details.

### Decision table

| Prefer embedding when… | Prefer referencing when… |
|---|---|
| Child data is bounded | Child data can grow without bound |
| Child data is normally read with parent | Child data is queried independently |
| Data is updated together | Related data changes independently/frequently |
| One-to-one or one-to-few relationship | One-to-many with many children or many-to-many |
| Duplication is limited and useful | Duplication is expensive or consistency-sensitive |
| Single-document atomicity helps | Data must live independently |

### Hospital design examples
- Embed `address` inside `patients`: address is usually read with the patient and has a small bounded structure.
- Embed a small list of current contact methods inside a patient only if its size is bounded and retrieved together.
- Reference patients and doctors from `appointments`: appointment history can grow large; patients/doctors are independently queried.
- Keep `medical_records` separate if history is high-volume and independently searched/analysed.
- Embed medicines inside one prescription if the list is bounded and always read with that prescription.
- Keep invoices/payment transactions separate if they have their own lifecycle and audit requirements.

### Schema design principles to mention
1. Design around the most common read and write patterns.
2. Embed bounded data that is frequently accessed together.
3. Reference unbounded/high-cardinality or independently managed data.
4. Avoid unbounded arrays and uncontrolled document growth.
5. Avoid unnecessary duplication, or define how duplicated values are updated.
6. Store dates as BSON Dates and money as a suitable numeric type (often Decimal128 for exact decimal values).
7. Add indexes that support real query patterns.
8. Add validation for important required fields and types.
9. Keep field names and data types consistent across documents.
10. Use transactions only when an operation must be atomic across multiple documents; do not use them to compensate for a poor schema by default.

## 2.10 Indexing fundamentals and index types

An index is a separate data structure that helps MongoDB locate documents without scanning every document. Indexes improve supported reads/sorts but consume storage and memory and add work to inserts, updates, and deletes.

### Common index types

| Index | Purpose / example |
|---|---|
| `_id` | Default unique index on `_id` |
| Single-field | `createIndex({ patient_id: 1 })` |
| Compound | `createIndex({ doctor_id: 1, appointment_date: 1 })` |
| Multikey | Automatically used when indexing an array field, e.g. `medical_history` |
| Text | Full-text word search across string fields |
| Geospatial | Location queries (`2dsphere` / `2d`) |
| Hashed | Hashed field index, often considered for hashed shard keys |
| Wildcard | Indexes variable/dynamic document fields |
| TTL | Automatically expires eligible documents after a time interval |
| Unique option | Prevents duplicate index key values |
| Partial | Indexes only documents satisfying a filter expression |
| Sparse option | Omits documents that do not contain the indexed field (with specific behavior) |

### Create, list, and remove indexes

```javascript
// Single field
db.patients.createIndex({ patient_id: 1 })

// Unique business identifier
db.patients.createIndex({ patient_id: 1 }, { unique: true })

// Compound index for doctor + appointment date
db.appointments.createIndex({ doctor_id: 1, appointment_date: 1 })

// Array field (multikey index created automatically)
db.patients.createIndex({ medical_history: 1 })

// Text index on medical record text fields
db.medical_records.createIndex({ diagnosis: "text", treatment: "text" })

// TTL example: expire session documents 3600 seconds after expiresAt
// Field must be a BSON Date
db.sessions.createIndex({ expiresAt: 1 }, { expireAfterSeconds: 0 })

// Partial index example
db.appointments.createIndex(
  { appointment_date: 1 },
  { partialFilterExpression: { status: "Pending" } }
)

// Inspect
db.patients.getIndexes()
db.appointments.getIndexes()

// Drop one index by name (get name from getIndexes())
db.patients.dropIndex("patient_id_1")
```

### Compound index field order and prefix rule
For `{ doctor_id: 1, appointment_date: 1 }`, queries on `doctor_id` alone or on both `doctor_id` and `appointment_date` can use the index prefix. A query only on `appointment_date` generally cannot efficiently use the prefix of this index by itself.

A common heuristic is **Equality → Sort → Range (ESR)** when designing a compound index, but validate the actual plan and workload. Index order is not arbitrary.

### Covered query
A query is covered when the index contains all fields required to match and return the results, so MongoDB does not need to fetch full documents.

```javascript
// Supporting index
db.patients.createIndex({ patient_id: 1, name: 1, age: 1 })

// Query and projection only use fields in that index
db.patients.find(
  { patient_id: "P101" },
  { _id: 0, patient_id: 1, name: 1, age: 1 }
).explain("executionStats")
```

For a truly covered query, ensure the projection does not require an unindexed field and exclude `_id` if it is not in the index. Explain output commonly shows an index scan without a document-fetch stage for a covered query.

### Index design mistakes
- Creating an index on every field: indexes cost space and slow writes.
- Choosing an index without examining actual filters/sorts.
- Ignoring compound index key order.
- Expecting an index to help every query or every regex.
- Forgetting to compare `totalDocsExamined`, `totalKeysExamined`, and returned count.
- Keeping redundant indexes with overlapping utility.

---

# 3. Unit 3 — Advanced MongoDB operations and performance

## 3.1 Aggregation framework

An aggregation pipeline processes documents through ordered stages. The output from one stage becomes the input to the next.

```javascript
db.collection.aggregate([
  { $match: { /* filter */ } },
  { $group: { _id: "$someField", total: { $sum: 1 } } },
  { $sort: { total: -1 } },
  { $limit: 5 },
  { $project: { _id: 0, group: "$_id", total: 1 } }
])
```

### High-value pipeline stages

| Stage | What it does |
|---|---|
| `$match` | Filters documents; like a query filter |
| `$project` | Selects, removes, renames, or computes fields |
| `$set` / `$addFields` | Adds or updates computed fields |
| `$unset` | Removes fields from pipeline documents |
| `$group` | Groups by a key and calculates accumulators |
| `$sort` | Sorts documents |
| `$limit` | Keeps first N documents |
| `$skip` | Skips first N documents |
| `$unwind` | Turns each array element into a separate pipeline document |
| `$lookup` | Left outer join with another collection in the same database |
| `$count` | Counts pipeline documents |
| `$sortByCount` | Groups by an expression, counts, and sorts descending |
| `$bucket` / `$bucketAuto` | Groups numeric/date values into ranges/buckets |
| `$facet` | Runs multiple sub-pipelines on the same input stream |
| `$replaceRoot` / `$replaceWith` | Replaces current document root |
| `$merge` | Writes pipeline output into a collection |
| `$out` | Writes pipeline output to a collection (replaces output collection) |

### Accumulators to memorize

| Accumulator | Meaning |
|---|---|
| `$sum` | Sum values or count documents using `$sum: 1` |
| `$avg` | Average |
| `$min` / `$max` | Minimum / maximum |
| `$first` / `$last` | First / last value in group order |
| `$push` | Collect values into an array (duplicates allowed) |
| `$addToSet` | Collect unique values |
| `$count` | Count in supported group contexts / stage syntax varies by context |

### Recipe A — patient count per city

```javascript
db.patients.aggregate([
  { $group: { _id: "$city", totalPatients: { $sum: 1 } } },
  { $sort: { totalPatients: -1 } },
  { $project: { _id: 0, city: "$_id", totalPatients: 1 } }
])
```

### Recipe B — appointments handled by each doctor

```javascript
db.appointments.aggregate([
  { $group: { _id: "$doctor_id", totalAppointments: { $sum: 1 } } },
  { $sort: { totalAppointments: -1 } },
  { $project: { _id: 0, doctor_id: "$_id", totalAppointments: 1 } }
])
```

### Recipe C — department-wise revenue

If billing already stores `department`, use the short pipeline:

```javascript
db.billing.aggregate([
  { $match: { payment_status: "Paid" } },
  { $group: { _id: "$department", totalRevenue: { $sum: "$amount" } } },
  { $sort: { totalRevenue: -1 } },
  { $project: { _id: 0, department: "$_id", totalRevenue: 1 } }
])
```

If department is available only from the doctor document, join it:

```javascript
db.billing.aggregate([
  { $match: { payment_status: "Paid" } },
  { $lookup: {
      from: "doctors",
      localField: "doctor_id",
      foreignField: "doctor_id",
      as: "doctor"
  } },
  { $unwind: "$doctor" },
  { $group: {
      _id: "$doctor.department",
      totalRevenue: { $sum: "$amount" }
  } },
  { $sort: { totalRevenue: -1 } }
])
```

### Recipe D — average consultation fee per specialization

```javascript
db.doctors.aggregate([
  { $group: {
      _id: "$specialization",
      averageFee: { $avg: "$consultation_fee" },
      doctorCount: { $sum: 1 }
  } },
  { $sort: { averageFee: -1 } },
  { $project: { _id: 0, specialization: "$_id", averageFee: 1, doctorCount: 1 } }
])
```

### Recipe E — most frequently diagnosed condition

```javascript
db.medical_records.aggregate([
  { $group: { _id: "$diagnosis", occurrences: { $sum: 1 } } },
  { $sort: { occurrences: -1 } },
  { $limit: 1 },
  { $project: { _id: 0, diagnosis: "$_id", occurrences: 1 } }
])
```

### Recipe F — top five doctors by completed appointments

```javascript
db.appointments.aggregate([
  { $match: { status: "Completed" } },
  { $group: { _id: "$doctor_id", completedAppointments: { $sum: 1 } } },
  { $sort: { completedAppointments: -1 } },
  { $limit: 5 },
  { $lookup: {
      from: "doctors",
      localField: "_id",
      foreignField: "doctor_id",
      as: "doctor"
  } },
  { $unwind: "$doctor" },
  { $project: {
      _id: 0,
      doctor_id: "$_id",
      doctor_name: "$doctor.name",
      specialization: "$doctor.specialization",
      completedAppointments: 1
  } }
])
```

### Recipe G — daily appointments

```javascript
db.appointments.aggregate([
  { $group: {
      _id: {
        $dateToString: { format: "%Y-%m-%d", date: "$appointment_date" }
      },
      total: { $sum: 1 }
  } },
  { $sort: { _id: 1 } }
])
```

### Recipe H — appointments by month

```javascript
db.appointments.aggregate([
  { $group: {
      _id: { $dateToString: { format: "%Y-%m", date: "$appointment_date" } },
      totalAppointments: { $sum: 1 }
  } },
  { $sort: { _id: 1 } }
])
```

### Recipe I — pending vs completed appointments

```javascript
db.appointments.aggregate([
  { $group: { _id: "$status", count: { $sum: 1 } } },
  { $sort: { count: -1 } }
])
```

### Recipe J — use `$unwind` to count medicine names

```javascript
db.prescriptions.aggregate([
  { $unwind: "$medicines" },
  { $group: { _id: "$medicines.name", timesPrescribed: { $sum: 1 } } },
  { $sort: { timesPrescribed: -1 } }
])
```

### Recipe K — patient details with appointment details using `$lookup`

```javascript
db.patients.aggregate([
  { $lookup: {
      from: "appointments",
      localField: "patient_id",
      foreignField: "patient_id",
      as: "appointments"
  } },
  { $project: { _id: 0, patient_id: 1, name: 1, appointments: 1 } }
])
```

`$lookup` normally produces an array in the `as` field. Use `$unwind` if you need one output row/document per joined item.

### Recipe L — join three entities (appointment + patient + doctor)

```javascript
db.appointments.aggregate([
  { $lookup: {
      from: "patients",
      localField: "patient_id",
      foreignField: "patient_id",
      as: "patient"
  } },
  { $unwind: "$patient" },
  { $lookup: {
      from: "doctors",
      localField: "doctor_id",
      foreignField: "doctor_id",
      as: "doctor"
  } },
  { $unwind: "$doctor" },
  { $project: {
      _id: 0,
      appointment_id: 1,
      appointment_date: 1,
      status: 1,
      patient_name: "$patient.name",
      doctor_name: "$doctor.name",
      specialization: "$doctor.specialization"
  } }
])
```

### Recipe M — multiple reports using `$facet`

```javascript
db.appointments.aggregate([
  { $facet: {
      byStatus: [
        { $group: { _id: "$status", count: { $sum: 1 } } }
      ],
      byDoctor: [
        { $group: { _id: "$doctor_id", count: { $sum: 1 } } },
        { $sort: { count: -1 } }
      ],
      recent: [
        { $sort: { appointment_date: -1 } },
        { $limit: 5 }
      ]
  } }
])
```

### Aggregation exam strategy
- Filter early with `$match` when possible.
- Place `$sort` and `$limit` sensibly; for “top N,” sort then limit.
- `$unwind` arrays before counting each array element separately.
- Group by the required dimension: `"$city"`, `"$doctor_id"`, `"$status"`, or a compound object such as `{ year: ..., month: ... }`.
- `$lookup` field names must match the stored reference values exactly.
- Use `$project` to make the final answer readable.
- Check whether amount should include only `Paid` payments or all invoices; state the chosen assumption.

## 3.2 Advanced querying and text search

### Text index and `$text`

```javascript
// One text index per collection; it may cover multiple text fields
db.medical_records.createIndex({ diagnosis: "text", treatment: "text" })

// Search words in indexed text fields
db.medical_records.find({ $text: { $search: "diabetes treatment" } })

// Return relevance score
db.medical_records.find(
  { $text: { $search: "diabetes" } },
  { score: { $meta: "textScore" }, diagnosis: 1, treatment: 1 }
).sort({ score: { $meta: "textScore" } })
```

Notes:
- Create a text index before using `$text`.
- A collection can have one classic text index, and that index may include multiple fields.
- Text indexes are for word-oriented text search, not a replacement for every substring/regex requirement.
- Current MongoDB products also offer MongoDB Search / Atlas Search capabilities; for a basic classroom self-managed text-search question, the classic text-index + `$text` pattern above is the expected concept unless the question specifies otherwise.

### `$expr` — compare fields in one document

```javascript
// Example: find invoices where paid amount exceeds a stored expected amount
db.billing.find({ $expr: { $gt: ["$amount", "$expected_amount"] } })
```

### `distinct()`

```javascript
db.patients.distinct("city")
db.appointments.distinct("status")
```

### `findOneAndUpdate()` / atomic update of one document

```javascript
db.appointments.findOneAndUpdate(
  { appointment_id: "A103", status: "Pending" },
  { $set: { status: "Completed" } },
  { returnDocument: "after" }
)
```

For a booking workflow, use a conditional update (for example, only when a seat/slot is still available) to reduce race conditions. If multiple documents must change together, consider a transaction.

## 3.3 Transactions (ACID)

A transaction groups multiple operations so they either commit together or are rolled back together. MongoDB writes to a single document are atomic by default; use multi-document transactions when business correctness requires atomicity across multiple documents or collections.

**ACID:**
- **Atomicity:** all transaction changes commit, or none do.
- **Consistency:** constraints/invariants remain satisfied.
- **Isolation:** concurrent work is handled according to transaction isolation/read concern behavior.
- **Durability:** committed writes are retained according to configured write concern/journaling.

### Hospital use case
Booking one appointment and creating its invoice/payment record should not leave a booking without its matching billing record if the second step fails.

### `mongosh` transaction template

Run this against a supported replica set or sharded cluster. Multi-document transactions are not supported on a standalone `mongod` deployment.

```javascript
const session = db.getMongo().startSession()

try {
  session.startTransaction()
  const hospital = session.getDatabase("HospitalDB")

  hospital.appointments.insertOne({
    appointment_id: "A201",
    patient_id: "P101",
    doctor_id: "D101",
    appointment_date: ISODate("2026-11-28T10:00:00Z"),
    status: "Confirmed",
    consultation_fee: 800
  })

  hospital.billing.insertOne({
    invoice_id: "B201",
    appointment_id: "A201",
    patient_id: "P101",
    doctor_id: "D101",
    department: "Cardiology",
    amount: 800,
    payment_status: "Pending",
    payment_date: null
  })

  session.commitTransaction()
  print("Transaction committed")
} catch (error) {
  session.abortTransaction()
  print("Transaction aborted: " + error)
  throw error
} finally {
  session.endSession()
}
```

**What to explain:** transaction started; both inserts used the session-bound database; commit made them visible as one unit; any error triggered abort; session ended in `finally`.

**Common viva trap:** adding `startTransaction()` around an ordinary one-document update is usually unnecessary because a single-document operation is already atomic.

## 3.4 Replication and replica sets

Replication maintains multiple copies of the same data set across `mongod` instances.

### Core terms
- **Primary:** normally receives writes and records them in the operation log (oplog).
- **Secondary:** asynchronously replicates operations from the primary; can serve eligible reads if read preference is configured.
- **Arbiter:** votes in elections but does not store a copy of the data; it is not a data-bearing backup.
- **Oplog:** capped operation log used by secondaries to replicate changes.
- **Election/failover:** if the primary becomes unavailable, eligible members hold an election and a secondary can become primary.
- **Replica set:** members that maintain the same data set; a common minimum fault-tolerant design uses three voting members, often distributed across failure domains.

### Why replication?
- High availability and automatic failover.
- Redundant copies of data.
- Read scaling in suitable workloads (with appropriate read preference; reads may be stale on secondaries).
- Disaster recovery support, though replication alone is not a substitute for backups.

### Local lab setup (conceptual commands)
Start separate `mongod` processes with the same replica-set name and distinct ports/dbpaths. Example terminal commands (paths must exist):

```bash
mongod --replSet rs0 --port 27017 --dbpath ./data/rs0-1
mongod --replSet rs0 --port 27018 --dbpath ./data/rs0-2
mongod --replSet rs0 --port 27019 --dbpath ./data/rs0-3
```

Connect to one member using `mongosh` and initiate a replica-set configuration:

```javascript
rs.initiate({
  _id: "rs0",
  members: [
    { _id: 0, host: "localhost:27017" },
    { _id: 1, host: "localhost:27018" },
    { _id: 2, host: "localhost:27019" }
  ]
})

rs.status()       // inspect member states
rs.conf()         // inspect configuration
db.hello()        // inspect replica-set/primary status
```

For production, use resolvable hostnames, authentication, TLS, correct networking, persistent storage, and a secure keyfile/internal authentication configuration. A toy localhost example is only for learning.

### Replication vs backup
Replication copies changes, including accidental deletion/corruption. Backup creates recoverable historical copies. A robust design needs both.

## 3.5 Sharding fundamentals

Sharding is horizontal partitioning: MongoDB distributes pieces of a collection across multiple shards to handle large data volume and workload.

### Sharded cluster components
- **Shards:** hold portions of the collection data; commonly deployed as replica sets.
- **`mongos`:** query router; application connects here.
- **Config servers:** keep cluster metadata.
- **Shard key:** field or fields used to distribute documents among shards.
- **Chunks/ranges and balancer:** data partitions are distributed and balanced across shards.

### Advantages
- Horizontal storage and throughput scaling.
- Data distributed across machines.
- Helps handle collections/workloads too large for one server.

### Risks / design concerns
- Poor shard key can create hotspots or uneven distribution.
- Queries that do not target the shard key may fan out to multiple shards (scatter/gather).
- Operational complexity increases.
- Resharding and balancing must be planned.

### Choosing a shard key — points to say
A good shard key should support common query filters, distribute writes/data reasonably evenly, have enough cardinality, and avoid monotonically increasing values that funnel writes to one range when using range-based sharding. Hashed sharding can spread values but may not preserve range locality. Choose based on actual workload.

### Example commands (cluster must already be configured)

```javascript
// On modern MongoDB versions, enableSharding is not required before shardCollection.
// In some older lab materials/releases you may still see it.
sh.enableSharding("HospitalDB")

// Example hashed shard key (choose only after workload analysis)
sh.shardCollection("HospitalDB.medical_records", { patient_id: "hashed" })

sh.status()
```

The above is a demonstration template, not a command to run on a standalone local server. Connect to the cluster through `mongos`. Confirm version-specific behavior with the installed server.

### Replication vs sharding — must-know comparison

| Replication | Sharding |
|---|---|
| Copies the same data set to multiple members | Splits data across multiple shards |
| Main goal: availability/redundancy | Main goal: horizontal scale/capacity |
| Primary/secondary roles | Shards + `mongos` + config servers |
| Does not by itself increase total data capacity linearly | Increases aggregate storage/throughput capacity |
| Does not replace backup | Does not replace backup |

## 3.6 Performance optimization and query profiling

### Explain a query

```javascript
db.patients.find({ patient_id: "P101" }).explain("executionStats")
db.appointments.find({ doctor_id: "D101" })
  .sort({ appointment_date: 1 })
  .explain("executionStats")
```

Important explain fields:
- `queryPlanner.winningPlan`: selected plan.
- `executionStats.nReturned`: documents returned.
- `executionStats.executionTimeMillis`: execution time (one observation, not a universal benchmark).
- `executionStats.totalKeysExamined`: index entries scanned.
- `executionStats.totalDocsExamined`: documents inspected.
- `COLLSCAN`: collection scan.
- `IXSCAN`: index scan.
- `FETCH`: fetch full documents after index lookup.

### COLLSCAN vs IXSCAN

| `COLLSCAN` | `IXSCAN` |
|---|---|
| Scans collection documents | Scans index entries |
| May examine many/all documents | Can narrow search using index bounds |
| Often costly on large collections for selective filters | Often faster for suitable indexed predicates |
| Not always bad: may be reasonable for tiny collections or low-selectivity queries | Not automatically fast: a poor index may scan many keys/documents |

### Basic optimization workflow
1. Identify the actual slow query/report.
2. Run `explain("executionStats")` before changing anything.
3. Look at winning plan, keys examined, docs examined, and returned count.
4. Identify filter and sort fields.
5. Add or adjust an index that supports the query shape.
6. Re-run explain and compare metrics.
7. Check write overhead and index storage; do not index everything.
8. Re-check with realistic data volume and representative values.

### Example: optimize appointment lookup

```javascript
// Before index
db.appointments.find({ doctor_id: "D101" })
  .sort({ appointment_date: 1 })
  .explain("executionStats")

// Index supports doctor equality + date ordering
db.appointments.createIndex({ doctor_id: 1, appointment_date: 1 })

// After index
db.appointments.find({ doctor_id: "D101" })
  .sort({ appointment_date: 1 })
  .explain("executionStats")
```

### Database profiler

```javascript
// Enable profiling for operations above 100 ms (example)
db.setProfilingLevel(1, { slowms: 100 })

// Read recent profile records
db.system.profile.find(
  {},
  { ts: 1, millis: 1, command: 1, docsExamined: 1, keysExamined: 1, nreturned: 1 }
).sort({ ts: -1 }).limit(10)

// Check profile status
db.getProfilingStatus()

// Turn profiler off
db.setProfilingLevel(0)
```

Profiling can add overhead and can capture query details, so use it deliberately. In a managed service, profiler availability/permissions can vary.

### Practical performance techniques
- Create indexes for frequent filters and sorts.
- Use projections to return only required fields.
- Use `limit()` for top-N or paginated results.
- Filter early in aggregation with `$match`.
- Avoid returning unbounded arrays/documents.
- Avoid repeated `$lookup` when embedding a bounded, frequently co-read subdocument is better.
- Use appropriate data types and avoid conversions on every query where possible.
- Use bulk operations for large batches when appropriate.
- Monitor real workloads rather than optimizing by intuition.

## 3.7 Backup and restore

MongoDB Database Tools provide `mongodump` and `mongorestore` for logical backup/restore.

Run these commands in a **terminal**, not inside `mongosh`.

```bash
# Dump one database to ./dump
mongodump --db=HospitalDB --out=./dump

# Restore that database from dump/HospitalDB
mongorestore --db=HospitalDB ./dump/HospitalDB

# URI-based examples for a secured/remote deployment
mongodump --uri="mongodb://USER:PASSWORD@HOST:27017/HospitalDB" --out=./backup
mongorestore --uri="mongodb://USER:PASSWORD@HOST:27017" ./backup/HospitalDB
```

Concepts to explain:
- A backup is a recoverable copy; restore writes the saved data back into a deployment.
- Logical backup is portable but may take time for large data sets.
- For point-in-time consistency during an active write workload, backup strategy must account for concurrent changes (for example, oplog-aware backup where supported/configured).
- Test restore procedures; an untested backup is not a reliable recovery plan.
- Protect backup files because they may contain confidential information.

## 3.8 Security basics — authentication and authorization

- **Authentication:** verifies who the client/user is.
- **Authorization:** decides what an authenticated user is allowed to do.
- **Role-based access control (RBAC):** assigns privileges through roles.
- **Least privilege:** give each account only required access.
- **Encryption in transit:** TLS protects network communication.
- **Encryption at rest:** protects stored data at the storage layer when configured.
- Use strong unique credentials, do not hard-code secrets, restrict network exposure, and audit access.

### Create a user with a built-in role (self-managed example)

```javascript
use HospitalDB

db.createUser({
  user: "hospitalAppUser",
  pwd: passwordPrompt(),
  roles: [ { role: "readWrite", db: "HospitalDB" } ]
})
```

`passwordPrompt()` is supported in `mongosh`. The server must be configured with access control for authentication to be enforced. Do not place real passwords into scripts, screenshots, or submissions. An application account should not receive `root`/administrator privileges unless there is a genuine operational need.

### Common built-in roles to know
- `read`: read data in a database.
- `readWrite`: read and modify data in a database.
- `dbAdmin`: database administration operations, not unrestricted full access.
- `userAdmin`: manage users/roles within its scope.
- `clusterAdmin`: cluster-level administration role.
- `root`: broad administrative access; do not use for normal application accounts.

## 3.9 Change streams

Change streams allow an application to subscribe to database changes rather than repeatedly polling a collection. They are available on replica sets and sharded clusters, not a plain standalone deployment.

### Watch new appointment inserts in `mongosh`

```javascript
const stream = db.appointments.watch([
  { $match: { operationType: "insert" } }
])

// Blocks while waiting for changes; insert a new appointment from another shell
while (stream.hasNext()) {
  const change = stream.next()
  printjson(change)
}

// When finished, close it
stream.close()
```

Change event fields often include `operationType`, `ns`, `documentKey`, and (for inserts) `fullDocument`. An insert-only filter can monitor new appointment registrations. Update/delete monitoring uses other `operationType` values.

## 3.10 Deployment and monitoring overview

### Deployment considerations
- Choose self-managed Community/Enterprise deployment or a managed cloud deployment according to requirements.
- Plan CPU, RAM, storage IOPS, disk capacity, network, backup, monitoring, access control, and availability.
- Use replica sets for availability; consider sharding only when scale/workload needs justify the added complexity.
- Place nodes across failure domains/availability zones where possible.
- Use TLS, authentication, authorization, network restrictions, and secrets management.
- Test backups, failover, upgrades, and recovery.
- Monitor disk use, memory/cache, connections, replication lag, query latency, slow operations, and index use.

### Useful admin/inspection commands

```javascript
show dbs
show collections
db.stats()
db.patients.stats()
db.serverStatus()
db.currentOp()
db.patients.getIndexes()
db.getProfilingStatus()
rs.status()       // on a replica set
sh.status()       // on a sharded cluster
```

Permissions and deployment type affect which commands are available.

## 3.11 Integration with applications — basic Node.js example

The syllabus says “introduction to MongoDB integration with applications and modern data-driven systems.” A typical flow is: application → official driver → connection URI → database → collection → CRUD operations. This is a concise Node.js illustration; the exam may ask only the concept.

```javascript
// Install in a Node project: npm install mongodb
const { MongoClient } = require("mongodb");

const uri = process.env.MONGODB_URI; // keep secrets in environment variables
const client = new MongoClient(uri);

async function main() {
  try {
    await client.connect();
    const db = client.db("HospitalDB");
    const patients = db.collection("patients");

    const patient = await patients.findOne({ patient_id: "P101" });
    console.log(patient);

    const result = await patients.updateOne(
      { patient_id: "P101" },
      { $set: { contact: "9999999999" } }
    );
    console.log("Matched:", result.matchedCount, "Modified:", result.modifiedCount);
  } finally {
    await client.close();
  }
}

main().catch(console.error);
```

**Do not confuse shell and driver syntax:** `db.collection.find()` is a mongosh shell expression; in a driver, methods are asynchronous and commonly return promises/cursors.

---

# 4. Mini-project patterns — adapt these to unseen case studies

## 4.1 E-Commerce Product Catalog Management

### Likely entities and collections
- `products`: product name, SKU, category, brand, description, price, stock, tags, attributes, active status.
- `categories`: category metadata (optional separate collection).
- `customers`: customer profile and addresses.
- `orders`: customer reference, item snapshots, total, status, dates.
- `payments`: payment lifecycle and transaction identifiers.

### Schema choice
- Embed bounded product attributes/variants when read with the product.
- Keep product reviews separate if they can grow without bound.
- Embed `items` inside an order because order line items are normally retrieved with the order; store price/name snapshots so later catalog price changes do not rewrite historical orders.
- Reference customer and product identifiers.

### Sample documents

```javascript
// products
{
  product_id: "PR101", name: "Wireless Mouse", sku: "WM-101",
  category: "Electronics", brand: "Acme", price: 799,
  stock: 50, tags: ["wireless", "computer"],
  attributes: { color: "Black", connectivity: "Bluetooth" },
  active: true
}

// orders
{
  order_id: "O101", customer_id: "C101",
  order_date: ISODate("2026-11-27"), status: "Paid",
  items: [
    { product_id: "PR101", name: "Wireless Mouse", quantity: 2, unit_price: 799 }
  ],
  total: 1598
}
```

### CRUD and query templates

```javascript
use EcommerceDB

db.products.insertOne({
  product_id: "PR101", name: "Wireless Mouse", sku: "WM-101",
  category: "Electronics", brand: "Acme", price: 799,
  stock: 50, tags: ["wireless", "computer"], active: true
})

// Products in one category, under a price ceiling
db.products.find({ category: "Electronics", price: { $lte: 2000 } })

// Products matching any tag
db.products.find({ tags: { $in: ["wireless", "gaming"] } })

// Stock below reorder level
db.products.find({ stock: { $lt: 10 } })

// Update inventory after sale (basic example)
db.products.updateOne({ product_id: "PR101" }, { $inc: { stock: -2 } })

// Top-selling products using embedded order items
db.orders.aggregate([
  { $unwind: "$items" },
  { $group: {
      _id: "$items.product_id",
      productName: { $first: "$items.name" },
      unitsSold: { $sum: "$items.quantity" },
      grossSales: { $sum: { $multiply: ["$items.quantity", "$items.unit_price"] } }
  } },
  { $sort: { unitsSold: -1 } },
  { $limit: 5 }
])

// Revenue by order status
db.orders.aggregate([
  { $group: { _id: "$status", totalOrders: { $sum: 1 }, revenue: { $sum: "$total" } } },
  { $sort: { revenue: -1 } }
])
```

### Index ideas

```javascript
db.products.createIndex({ product_id: 1 }, { unique: true })
db.products.createIndex({ category: 1, price: 1 })
db.products.createIndex({ sku: 1 }, { unique: true })
db.products.createIndex({ name: "text", description: "text" })
db.orders.createIndex({ customer_id: 1, order_date: -1 })
db.orders.createIndex({ status: 1, order_date: -1 })
```

### Likely examiner asks
1. Design a product document with nested attributes and tags.
2. Insert multiple products from different categories.
3. Find products in a price range.
4. Find products with one of several tags using `$in`.
5. Update stock after a sale using `$inc`.
6. Remove discontinued products.
7. Search product name/description using a text index.
8. Find the top-selling products using `$unwind` + `$group`.
9. Calculate sales/revenue by category.
10. Add unique and compound indexes and compare execution plans.
11. Explain how to avoid overselling stock; use conditional update and/or transaction where multiple records must change atomically.
12. Explain why order items preserve the purchase-time price rather than always reading the current product price.

## 4.2 Library Management Document Database

### Likely entities and collections
- `books`: ISBN, title, authors, category, publisher, publication year, tags, copies/availability.
- `members`: member identity, contact, membership type, join date.
- `loans`: member reference, book reference, issue date, due date, return date, status.
- `fines`: loan reference, amount, payment status.

### Model design
- Embed bounded book metadata such as author list and edition details.
- Keep loans separate because each book/member can have a growing loan history and each loan has its own status/dates.
- A small bounded set of contact details can be embedded in a member document.
- Refer to books and members in loan records.

### Sample documents and queries

```javascript
use LibraryDB

db.books.insertOne({
  isbn: "9780000000001", title: "Database Systems",
  authors: ["A. Author", "B. Author"], category: "Computing",
  publisher: "Tech Press", publication_year: 2024,
  tags: ["database", "mongodb"], total_copies: 5, available_copies: 3
})

db.members.insertOne({
  member_id: "M101", name: "Aarav Sharma", email: "aarav@example.com",
  membership_type: "Student", joined_on: ISODate("2026-01-10")
})

db.loans.insertOne({
  loan_id: "L101", member_id: "M101", isbn: "9780000000001",
  issue_date: ISODate("2026-11-01"), due_date: ISODate("2026-11-15"),
  return_date: null, status: "Issued"
})

// Search by category
db.books.find({ category: "Computing" })

// Books matching all tags
db.books.find({ tags: { $all: ["database", "mongodb"] } })

// Overdue loans (as of a supplied date)
db.loans.find({
  status: "Issued",
  due_date: { $lt: ISODate("2026-11-27T00:00:00Z") }
})

// Total issued/returned loans by status
db.loans.aggregate([
  { $group: { _id: "$status", total: { $sum: 1 } } },
  { $sort: { total: -1 } }
])

// Most borrowed books
db.loans.aggregate([
  { $group: { _id: "$isbn", borrowCount: { $sum: 1 } } },
  { $sort: { borrowCount: -1 } },
  { $limit: 5 },
  { $lookup: { from: "books", localField: "_id", foreignField: "isbn", as: "book" } },
  { $unwind: "$book" },
  { $project: { _id: 0, isbn: "$_id", title: "$book.title", borrowCount: 1 } }
])

// Return a book (simple document update)
db.loans.updateOne(
  { loan_id: "L101", status: "Issued" },
  { $set: { status: "Returned", return_date: new Date() } }
)
```

### Index ideas

```javascript
db.books.createIndex({ isbn: 1 }, { unique: true })
db.books.createIndex({ title: "text", authors: "text" })
db.loans.createIndex({ member_id: 1, issue_date: -1 })
db.loans.createIndex({ status: 1, due_date: 1 })
```

### Likely examiner asks
- Find a book by ISBN/title/author.
- List books in a category or with all specified tags.
- Find currently overdue loans.
- Count loans per member.
- Find most borrowed books.
- Join a loan with member and book details using `$lookup`.
- Update a loan to returned and update available copy count safely.
- Explain how a transaction can keep loan creation and copy-count update consistent.

## 4.3 IoT Sensor Data Analytics System

### Likely entities and collections
- `sensors`: sensor metadata, device type, location, installed date, status.
- `sensor_readings` or a time-series collection: sensor ID, timestamp, temperature, humidity, pressure, vibration, battery, etc.
- `alerts`: sensor reference, threshold, observed value, time, severity, resolution status.

### Sample reading

```javascript
{
  sensor_id: "S101",
  timestamp: ISODate("2026-11-27T10:00:00Z"),
  location: "Factory-A",
  readings: { temperature: 37.5, humidity: 61.2, pressure: 1008.4 },
  status: "Normal"
}
```

### Optional MongoDB time-series collection

For high-volume time-stamped sensor observations, a time-series collection may be appropriate. Use a BSON Date time field and a stable metadata field.

```javascript
db.createCollection("sensor_readings_ts", {
  timeseries: {
    timeField: "timestamp",
    metaField: "metadata",
    granularity: "minutes"
  }
})

// Example time-series document
db.sensor_readings_ts.insertOne({
  timestamp: ISODate("2026-11-27T10:00:00Z"),
  metadata: { sensor_id: "S101", site: "Factory-A", sensor_type: "temperature" },
  value: 37.5
})
```

### Analytics patterns

```javascript
// Average temperature per sensor
db.sensor_readings.aggregate([
  { $group: { _id: "$sensor_id", avgTemperature: { $avg: "$readings.temperature" } } },
  { $sort: { avgTemperature: -1 } }
])

// Readings above a threshold
db.sensor_readings.find({ "readings.temperature": { $gt: 40 } })

// Average temperature per hour in a date window
db.sensor_readings.aggregate([
  { $match: {
      timestamp: {
        $gte: ISODate("2026-11-27T00:00:00Z"),
        $lt: ISODate("2026-11-28T00:00:00Z")
      }
  } },
  { $group: {
      _id: {
        sensor_id: "$sensor_id",
        hour: { $dateToString: { format: "%Y-%m-%d %H:00", date: "$timestamp" } }
      },
      avgTemperature: { $avg: "$readings.temperature" },
      maxTemperature: { $max: "$readings.temperature" },
      readingCount: { $sum: 1 }
  } },
  { $sort: { "_id.hour": 1 } }
])

// Count alerts by severity
db.alerts.aggregate([
  { $group: { _id: "$severity", alertCount: { $sum: 1 } } },
  { $sort: { alertCount: -1 } }
])
```

### Index ideas

```javascript
db.sensor_readings.createIndex({ sensor_id: 1, timestamp: -1 })
db.alerts.createIndex({ status: 1, created_at: -1 })
db.sensors.createIndex({ sensor_id: 1 }, { unique: true })
```

### Scale/performance points
- Time-series collections can optimize storage/queries for time-stamped measurements.
- Store sensor identity/site/type in metadata when stable.
- Use time-window `$match` early and appropriate compound indexes for sensor/time queries.
- Avoid one giant embedded array of all readings inside a sensor document.
- Consider sharding for data volume/throughput only after query patterns and shard key are analysed.
- Use retention/TTL policies only when data-retention requirements permit deletion.

### Likely examiner asks
- Insert sensor readings and filter by sensor/date range.
- Find maximum/average temperature per sensor.
- Group readings hourly/daily.
- Find abnormal readings over threshold.
- Count alerts per site/severity.
- Explain time-series collection, indexing, sharding, retention, and high-volume ingestion.

## 4.4 Social Media Analytics and User Activity System

### Likely entities and collections
- `users`: profile, handle, joined date, follower count or relationships.
- `posts`: author ID, text, hashtags, timestamp, visibility.
- `comments`: post ID, user ID, text, timestamp (separate for high-volume/unbounded comments).
- `likes`: post ID, user ID, timestamp (separate if very numerous or independently queried).
- `activity_logs`: user ID, action type, timestamp, metadata.

### Modeling choices
- Embed a small bounded profile/settings object in `users`.
- Do not keep an unlimited history of comments or likes as a single ever-growing array in a user/post document.
- Reference users from posts/comments/likes.
- Embed a few stable tags or counters where doing so serves the workload; design update rules for counters.

### Sample documents and query patterns

```javascript
use SocialDB

db.posts.insertOne({
  post_id: "POST101", user_id: "U101",
  text: "Learning MongoDB aggregation pipelines",
  hashtags: ["mongodb", "database"],
  created_at: ISODate("2026-11-27T10:00:00Z"),
  visibility: "Public", likes_count: 25
})

// Posts by a user, newest first
db.posts.find({ user_id: "U101" }).sort({ created_at: -1 }).limit(20)

// Posts containing all required hashtags
db.posts.find({ hashtags: { $all: ["mongodb", "database"] } })

// Count posts per user
db.posts.aggregate([
  { $group: { _id: "$user_id", postCount: { $sum: 1 } } },
  { $sort: { postCount: -1 } },
  { $limit: 10 }
])

// Most used hashtags
db.posts.aggregate([
  { $unwind: "$hashtags" },
  { $group: { _id: "$hashtags", usageCount: { $sum: 1 } } },
  { $sort: { usageCount: -1 } },
  { $limit: 10 }
])

// Activity per user/action type
db.activity_logs.aggregate([
  { $group: {
      _id: { user_id: "$user_id", action: "$action_type" },
      count: { $sum: 1 }
  } },
  { $sort: { count: -1 } }
])
```

### Index ideas

```javascript
db.posts.createIndex({ user_id: 1, created_at: -1 })
db.posts.createIndex({ hashtags: 1 })
db.posts.createIndex({ text: "text" })
db.comments.createIndex({ post_id: 1, created_at: 1 })
db.activity_logs.createIndex({ user_id: 1, timestamp: -1 })
```

### Transactions and replication discussion
- Like counter + like record may require an atomic strategy depending on correctness needs. Use a transaction when multiple documents must change together, or design idempotent/reconciliation logic for counters.
- Replication can improve availability; secondaries may have replication lag.
- Sharding can distribute a large post/activity collection, but the shard key must suit common access patterns and distribute writes.
- Change streams can notify feed/analytics/notification services about new posts or activity.

### Likely examiner asks
- Find a user's latest posts.
- Find posts with selected hashtags.
- Count posts per user.
- Find trending hashtags using `$unwind` + `$group` + `$sort`.
- Find top active users by activity count.
- Join post with author details.
- Explain why comments/likes may be separate rather than unbounded embedded arrays.
- Explain replication, transactions, indexes, and sharding.

---

# 5. High-probability question bank

These are **question patterns**, not a claim that every exact question will appear. The list deliberately covers the topics in both supplied units and uses the case-study style of the uploaded handout.

## 5.1 Database design and modeling questions
1. Design a MongoDB database for a hospital/e-commerce/library/IoT/social platform and identify collections.
2. Create a document schema for each entity with suitable BSON types.
3. Identify primary/domain keys and create unique indexes where required.
4. Show a nested document and query a nested field with dot notation.
5. Store repeating values in an array and query them.
6. Decide which data should be embedded and which should be referenced; justify each decision.
7. Model one-to-one, one-to-many, and many-to-many relationships.
8. Explain how unbounded arrays cause document-growth problems and redesign the schema.
9. Show a hybrid model using embedded snapshots plus references.
10. Explain schema flexibility and how schema validation can enforce critical structure.
11. Model audit/history records without putting an unlimited history array into one parent document.
12. Explain denormalization and how to manage duplicated data consistently.

## 5.2 CRUD and basic querying questions
13. Create a database and all collections for a stated scenario.
14. Insert one document and multiple documents.
15. Retrieve all records and one record by ID.
16. Update one document and multiple documents.
17. Delete one matching document and all documents matching a condition.
18. Use upsert to create a record if it does not exist.
19. Increment/decrement a numeric field.
20. Add/remove array values with `$push`, `$addToSet`, and `$pull`.
21. Find records using `$gt`, `$gte`, `$lt`, `$lte`, `$eq`, and `$ne`.
22. Find records with `$in` and `$nin`.
23. Combine conditions using `$and`, `$or`, `$nor`, and `$not`.
24. Find documents where a field exists/does not exist or has a particular BSON type.
25. Search fields with regular expressions.
26. Find dates between two timestamps.
27. Query arrays using direct matching, `$all`, `$size`, and `$elemMatch`.
28. Query nested objects with dot notation.
29. Return selected fields using projection.
30. Sort ascending/descending and return top N using `limit()`.
31. Implement pagination using `skip()` and `limit()`.
32. Explain cursors and iterate through large results.
33. Count documents and find distinct values.

## 5.3 Index and performance questions
34. Create an index on a frequently searched field.
35. Create a compound index for two filter/sort fields.
36. Create a unique index to prevent duplicate identifiers.
37. Explain index types: single, compound, multikey, text, geospatial, hashed, wildcard, TTL, partial, sparse.
38. Demonstrate a text index and search.
39. Explain how a compound index prefix works.
40. Use `explain("executionStats")` and interpret key fields.
41. Compare `COLLSCAN` and `IXSCAN`.
42. Create a covered query and explain why no full document fetch is required.
43. Find slow queries using the profiler.
44. Optimize an aggregation or filter query using early `$match`, projection, and indexes.
45. Explain why indexes can slow writes and consume storage.

## 5.4 Aggregation questions
46. Count records per city/category/status.
47. Find total/average/minimum/maximum amount per group.
48. Calculate revenue by month/department/category.
49. Find top N records/groups.
50. Count bookings/orders/loans per user/provider.
51. Find the most common diagnosis/product/category/hashtag.
52. Flatten an array using `$unwind` and calculate per-element statistics.
53. Join two collections using `$lookup`.
54. Join a record with multiple related collections.
55. Use `$project` to rename/computed fields.
56. Group records by date using `$dateToString`.
57. Use `$bucket` or `$bucketAuto` to group values into ranges.
58. Use `$facet` to produce multiple summary reports from the same input.
59. Explain the difference between `find()` and `aggregate()`.
60. Explain why `$match` is commonly placed early in an aggregation pipeline.

## 5.5 Advanced concept questions
61. Explain text search and limitations of classic text indexes.
62. Explain transactions and ACID properties.
63. Implement a transaction that updates/inserts in multiple collections.
64. Explain single-document atomicity vs multi-document transactions.
65. Explain replica-set roles, oplog, elections, and failover.
66. Configure/inspect a basic replica set.
67. Explain replication lag and reading from secondaries.
68. Explain sharding and its components.
69. Compare replication and sharding.
70. Choose a shard key and justify it.
71. Explain how a bad shard key causes hotspots or scatter/gather queries.
72. Explain backup vs replication and `mongodump`/`mongorestore`.
73. Create a user with a limited role and distinguish authentication from authorization.
74. Explain least privilege, TLS, encryption at rest, and secrets management.
75. Create a collection with JSON Schema validation.
76. Watch inserts using a change stream.
77. Explain monitoring metrics and deployment considerations.
78. Connect a Node.js/Python application using a MongoDB driver.
79. Explain when to use a time-series collection for IoT data.
80. Explain how MongoDB may support dashboards, analytics pipelines, and event-driven systems.

---

# 6. Schema validation — practical template

MongoDB is flexible, but critical fields can be validated with `$jsonSchema`.

```javascript
db.createCollection("patients_validated", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["patient_id", "name", "age", "city"],
      properties: {
        patient_id: { bsonType: "string", description: "must be a string and is required" },
        name: { bsonType: "string" },
        age: { bsonType: ["int", "long"], minimum: 0, maximum: 130 },
        gender: { enum: ["Male", "Female", "Other"] },
        city: { bsonType: "string" },
        contact: { bsonType: "string" },
        medical_history: {
          bsonType: "array",
          items: { bsonType: "string" }
        },
        registered_date: { bsonType: "date" }
      }
    }
  },
  validationLevel: "strict",
  validationAction: "error"
})

// Valid insert
db.patients_validated.insertOne({
  patient_id: "P201", name: "Test Patient", age: 30,
  gender: "Other", city: "Delhi", medical_history: [],
  registered_date: new Date()
})

// Invalid insert: age is a string and required city is missing
// This should be rejected by the validator.
db.patients_validated.insertOne({
  patient_id: "P202", name: "Invalid Patient", age: "thirty"
})
```

- `validationLevel: "strict"` applies validation to inserts and updates.
- `validationAction: "error"` rejects invalid writes; `"warn"` can log a warning instead of rejecting, depending on configuration.

---

# 7. Extra reusable patterns likely to be useful in a case study

## 7.1 Conditional inventory/slot update

```javascript
// Only decrement if stock is at least 1
db.products.updateOne(
  { product_id: "PR101", stock: { $gte: 1 } },
  { $inc: { stock: -1 } }
)
```

Check `matchedCount` / `modifiedCount` in an application. In a shell demonstration, inspect the result. A conditional single-document update is atomic for that document. When multiple documents/collections must remain consistent, use a transaction.

## 7.2 Bulk writes

```javascript
db.products.bulkWrite([
  { insertOne: { document: { product_id: "PR201", name: "Cable", stock: 100 } } },
  { updateOne: { filter: { product_id: "PR101" }, update: { $inc: { stock: 10 } } } },
  { deleteOne: { filter: { product_id: "PR999" } } }
])
```

## 7.3 Find and update arrays of embedded documents

```javascript
// Update one matching embedded medicine using arrayFilters
db.prescriptions.updateOne(
  { prescription_id: "PR101" },
  { $set: { "medicines.$[m].frequency": "Twice daily" } },
  { arrayFilters: [ { "m.name": "Medicine A" } ] }
)
```

## 7.4 `countDocuments()` vs `estimatedDocumentCount()`

```javascript
db.patients.countDocuments({ city: "Delhi" })
db.patients.estimatedDocumentCount()
```

`countDocuments(filter)` counts documents matching the filter. `estimatedDocumentCount()` provides a fast collection-wide estimate based on collection metadata and does not accept a filter.

## 7.5 Unique and compound constraints

```javascript
db.patients.createIndex({ patient_id: 1 }, { unique: true })
db.appointments.createIndex({ appointment_id: 1 }, { unique: true })

// Prevent duplicate appointment for the same doctor at same slot, if this
// precisely matches the business rule and data model:
db.appointments.createIndex(
  { doctor_id: 1, appointment_date: 1 },
  { unique: true }
)
```

Only use the last unique index if the business rule truly says a doctor can have only one appointment at that exact timestamp. Data constraints must reflect the actual scenario.

---

# 8. Viva preparation — concise answers

## 8.1 Unit 2 viva

**1. What is MongoDB?**  
A document-oriented NoSQL database that stores records as BSON documents inside collections.

**2. What is NoSQL?**  
A family of non-relational database systems designed around models such as document, key-value, wide-column, and graph.

**3. What is a document?**  
A BSON object containing field-value pairs; fields can contain scalars, nested objects, and arrays.

**4. What is a collection?**  
A group of documents, broadly comparable to a relational table.

**5. What is BSON?**  
A binary-encoded, JSON-like data format with additional types such as ObjectId, Date, and Decimal128.

**6. What is `_id`?**  
The unique identifier field required in every document within a collection; MongoDB generates an ObjectId if omitted in the usual case.

**7. Does MongoDB require every document to have the same fields?**  
No. The document model is flexible, although validation can enforce a schema.

**8. Difference between `mongod` and `mongosh`?**  
`mongod` is the server process; `mongosh` is the interactive shell/client.

**9. What is `mongos`?**  
The query router used by clients to access a sharded cluster.

**10. What is CRUD?**  
Create, Read, Update, Delete.

**11. `insertOne()` vs `insertMany()`?**  
One document vs multiple documents in a single insert operation.

**12. `updateOne()` vs `updateMany()`?**  
Update first matching document vs all matching documents.

**13. `$set` vs `$inc`?**  
`$set` assigns a value; `$inc` adds a numeric increment.

**14. `$push` vs `$addToSet`?**  
`$push` always appends; `$addToSet` appends only if the value is not already present.

**15. `$pull`?**  
Removes array elements matching a condition.

**16. `$in`?**  
Matches if a field equals any value in the given list; for an array field, it can match if an array element matches.

**17. `$nin`?**  
Matches values not in a list and also matches documents where the field is missing.

**18. `$all` vs `$in`?**  
`$all` requires all listed values to occur in the array; `$in` requires at least one listed value to match.

**19. `$elemMatch`?**  
Requires one array element to satisfy all conditions inside the operator.

**20. What is projection?**  
Selecting which fields are returned from a query.

**21. What does sort value `1` mean?**  
Ascending order; `-1` means descending.

**22. What is a cursor?**  
An iterator-like object representing query results, fetched in batches.

**23. Why use `limit()`?**  
To restrict result count and avoid returning unnecessary records.

**24. What is an index?**  
A data structure that helps MongoDB locate matching documents efficiently.

**25. Default index?**  
The unique index on `_id`.

**26. What is a compound index?**  
An index on multiple fields; field order matters.

**27. What is a multikey index?**  
An index automatically created/used for an indexed array field, indexing array values.

**28. What is a unique index?**  
An index that prevents duplicate index-key values according to its rules.

**29. What is a TTL index?**  
A time-to-live index that automatically removes eligible documents after a configured time relative to a Date field.

**30. What is embedding?**  
Placing related data inside the same document.

**31. What is referencing?**  
Storing another document's identifier so related data can be retrieved separately.

**32. When should we embed?**  
When related data is bounded, commonly read together, and often updated together.

**33. When should we reference?**  
For high-cardinality/unbounded data, independently queried entities, or relationships where duplication is undesirable.

**34. What is denormalization?**  
Storing some duplicated/combined data to improve read patterns and reduce joins; it requires a consistency strategy.

**35. What is schema validation?**  
Rules that reject or warn on documents that do not meet specified field/type/constraint requirements.

## 8.2 Unit 3 viva

**36. What is aggregation?**  
A pipeline that processes documents through stages to filter, transform, group, join, and calculate summaries.

**37. What is `$match`?**  
Filters documents in a pipeline.

**38. What is `$group`?**  
Groups documents by an expression and calculates aggregates.

**39. What is `$unwind`?**  
Creates one pipeline document for each element in an array.

**40. What is `$lookup`?**  
A left outer join stage that combines matching documents from another collection in the same database.

**41. What is `$project`?**  
Controls output fields and can compute/rename fields.

**42. What is `$facet`?**  
Runs multiple sub-pipelines on the same input documents and returns their results together.

**43. Why put `$match` early?**  
To reduce the number of documents processed by later stages and potentially use indexes.

**44. What is text search?**  
Searching indexed string content using a text index and `$text` in the classic self-managed feature.

**45. How many classic text indexes can a collection have?**  
One; it can cover multiple fields.

**46. What is a transaction?**  
A group of operations that commits atomically or aborts as a whole.

**47. What does ACID stand for?**  
Atomicity, Consistency, Isolation, Durability.

**48. Are single-document writes atomic?**  
Yes. A multi-document transaction is needed when atomicity must span multiple documents/collections.

**49. What is replication?**  
Maintaining multiple copies of a data set across replica-set members.

**50. Primary vs secondary?**  
The primary normally accepts writes; secondaries replicate the primary's oplog.

**51. What is an oplog?**  
A capped operation log used to replicate changes to secondary members.

**52. What is failover?**  
The replica set elects a new primary when the current primary becomes unavailable.

**53. Does replication replace backup?**  
No. Replication also replicates accidental changes/deletions; backups provide recovery points.

**54. What is sharding?**  
Distributing a collection's data across multiple shards for horizontal scaling.

**55. What is a shard key?**  
The field or fields MongoDB uses to distribute documents across shards.

**56. What does `mongos` do?**  
Routes client operations to relevant shards in a sharded cluster.

**57. What is a scatter/gather query?**  
A query that has to be sent to multiple/all shards because it cannot be targeted efficiently.

**58. Replication vs sharding?**  
Replication copies data for availability; sharding partitions data for scale.

**59. What is `COLLSCAN`?**  
A query plan stage that scans collection documents.

**60. What is `IXSCAN`?**  
A query plan stage that scans index entries.

**61. What is `explain()`?**  
It returns query planning/execution information so the query plan and resource work can be analysed.

**62. What does `totalDocsExamined` mean?**  
The number of document examinations performed, not merely the number returned.

**63. What is a covered query?**  
A query whose filter and returned fields can be satisfied entirely from an index without fetching documents.

**64. Why can too many indexes be harmful?**  
They consume disk/memory and must be maintained during writes.

**65. What is profiling?**  
Capturing information about database operations to help identify slow or expensive queries.

**66. What are `mongodump` and `mongorestore`?**  
Database Tools for creating logical backups and restoring them.

**67. Authentication vs authorization?**  
Authentication verifies identity; authorization determines permitted actions.

**68. What is RBAC?**  
Role-based access control: privileges are assigned through roles.

**69. What is least privilege?**  
Grant users only the permissions required for their tasks.

**70. What is a change stream?**  
A subscription to real-time database changes on a replica set or sharded cluster.

**71. Does a standalone server support change streams?**  
Change streams require a replica set or sharded cluster.

**72. What is a time-series collection?**  
A collection optimized for time-stamped measurements with a configured time field and optional metadata field.

**73. What is a monitoring metric to watch?**  
Examples include query latency, slow operations, CPU/memory, disk, connections, replication lag, and index usage.

**74. What is a driver?**  
A language-specific library that lets an application connect to MongoDB and execute database operations.

**75. How do you handle secrets in an application?**  
Use environment/secret management, restrict access, rotate credentials, and never commit credentials to source control.

---

# 9. Common mistakes that lose practical marks

1. **Using SQL syntax:** MongoDB shell queries are JavaScript-like documents, not `SELECT * FROM ...`.
2. **Wrong collection/field names:** `$lookup` fails logically if `localField`/`foreignField` values or names do not match.
3. **String dates:** storing dates as strings makes date comparisons/sorts unreliable; use BSON Date.
4. **Wrong update shape:** `updateOne(filter, { field: value })` is usually wrong for a modifier update; use `$set`, `$inc`, etc. (or a deliberate replacement operation).
5. **Deleting too much:** a missing/empty filter in `deleteMany()` can remove every document. Preview the filter first.
6. **Mixing projection inclusion/exclusion:** do not mix them except for `_id`.
7. **Incorrect array logic:** `$in` means at least one; `$all` means all; `$elemMatch` means same array element satisfies multiple conditions.
8. **Aggregation stage order:** `$sort` must precede `$limit` for top-N; `$unwind` is needed when counting each array item separately.
9. **Wrong grouping key:** group by the actual field path such as `"$doctor_id"`, not the literal string `"doctor_id"`.
10. **Bad `$lookup`:** `from` is a collection name, `localField` and `foreignField` must carry matching values, `as` is an output array field.
11. **No index validation:** create the index, then show the query plan; do not simply claim it made the query faster.
12. **Index everything:** extra indexes carry storage and write costs.
13. **Confusing replication with sharding:** one copies; the other partitions.
14. **Transaction on standalone:** multi-document transactions require a supported replica set or sharded cluster.
15. **Confusing terminal commands and shell commands:** `mongodump`/`mongorestore` are terminal commands; `db.collection.find()` is run in `mongosh`.
16. **Treating a replica set as a backup:** replication does not protect against all accidental logical changes.
17. **Ignoring access control:** a user/role setup is not fully enforced unless server access control is configured.
18. **Unbounded embedded arrays:** comments, readings, events, transactions, and historical records may grow indefinitely; model them separately when appropriate.
19. **No sample data:** a query cannot demonstrate meaningful output if the necessary collections/fields/documents were never inserted.
20. **No explanation:** after each important command, be ready to say what it does and why it is needed.

---

# 10. Last-minute command sheet

```javascript
// Database and collections
use HospitalDB
show dbs
show collections
db.createCollection("patients")

// Insert and read
db.patients.insertOne({ patient_id: "P1", name: "Asha", age: 30 })
db.patients.insertMany([{ patient_id: "P2", name: "Ravi", age: 40 }])
db.patients.find()
db.patients.findOne({ patient_id: "P1" })
db.patients.countDocuments({ age: { $gt: 30 } })
db.patients.distinct("city")

// Filter and projection
db.patients.find({ age: { $gte: 18, $lte: 60 } })
db.patients.find({ city: { $in: ["Delhi", "Noida"] } })
db.patients.find({ $or: [{ age: { $gt: 50 } }, { city: "Delhi" }] })
db.patients.find({ name: { $regex: "^A", $options: "i" } })
db.patients.find({}, { _id: 0, name: 1, age: 1 })

// Sort and pagination
db.patients.find().sort({ age: -1 }).limit(5)
db.patients.find().sort({ patient_id: 1 }).skip(10).limit(10)

// Update and delete
db.patients.updateOne({ patient_id: "P1" }, { $set: { city: "Delhi" } })
db.patients.updateMany({ city: "Delhi" }, { $inc: { visits: 1 } })
db.patients.updateOne({ patient_id: "P1" }, { $addToSet: { medical_history: "Asthma" } })
db.patients.deleteOne({ patient_id: "P2" })
db.patients.deleteMany({ status: "Inactive" })

// Indexes
db.patients.createIndex({ patient_id: 1 }, { unique: true })
db.appointments.createIndex({ doctor_id: 1, appointment_date: 1 })
db.patients.getIndexes()
db.patients.dropIndex("patient_id_1")

// Explain
db.patients.find({ patient_id: "P1" }).explain("executionStats")

// Aggregation
db.patients.aggregate([
  { $group: { _id: "$city", count: { $sum: 1 } } },
  { $sort: { count: -1 } }
])

// Lookup
db.patients.aggregate([
  { $lookup: { from: "appointments", localField: "patient_id", foreignField: "patient_id", as: "appointments" } }
])

// Text search
db.medical_records.createIndex({ diagnosis: "text", treatment: "text" })
db.medical_records.find({ $text: { $search: "diabetes" } })

// Administration
show dbs
db.stats()
db.serverStatus()
db.setProfilingLevel(1, { slowms: 100 })
db.setProfilingLevel(0)
rs.status()
sh.status()
```

---

# 11. Exam execution checklist

Before submitting, check each relevant item:

- [ ] Correct database name selected.
- [ ] Required collections created.
- [ ] Fields and sample values follow the case study.
- [ ] At least the required number of sample records inserted.
- [ ] CRUD commands use correct filters and update operators.
- [ ] Date values are BSON Dates and date ranges use correct boundaries.
- [ ] `$in`, `$nin`, logical, regex, array, and nested-field queries are shown if asked.
- [ ] Projection/sort/limit are applied correctly.
- [ ] Aggregation has the right grouping key, accumulators, and stage order.
- [ ] `$lookup` uses correct collection and matching reference fields.
- [ ] Indexes match the query pattern and are verified with `getIndexes()` / `explain()`.
- [ ] Transaction is only claimed to run on a supported replica set/sharded deployment.
- [ ] Replica set and sharding concepts are not mixed up.
- [ ] Validation rules match the data being inserted.
- [ ] `mongodump` / `mongorestore` are shown as terminal commands.
- [ ] Destructive commands are narrowly filtered.
- [ ] You can explain every command in one or two sentences.

---

# 12. Official references for checking syntax and current behavior

These are the MongoDB documentation pages used to verify the command patterns and important deployment caveats. The exact features available can depend on your server version and deployment type.

1. [MongoDB manual — CRUD operations in mongosh](https://www.mongodb.com/docs/mongodb-shell/crud/)
2. [MongoDB manual — mongosh methods](https://www.mongodb.com/docs/mongodb-shell/reference/methods/)
3. [MongoDB manual — BSON types](https://www.mongodb.com/docs/manual/reference/bson-types/)
4. [MongoDB manual — query predicates/operators](https://www.mongodb.com/docs/manual/reference/mql/query-predicates/)
5. [MongoDB manual — data modeling best practices](https://www.mongodb.com/docs/manual/data-modeling/best-practices/)
6. [MongoDB manual — references in a schema](https://www.mongodb.com/docs/manual/data-modeling/referencing/)
7. [MongoDB manual — index types](https://www.mongodb.com/docs/manual/core/indexes/index-types/)
8. [MongoDB manual — query optimization](https://www.mongodb.com/docs/manual/core/query-optimization/)
9. [MongoDB manual — aggregation pipeline](https://www.mongodb.com/docs/manual/core/aggregation-pipeline/)
10. [MongoDB manual — `$lookup`](https://www.mongodb.com/docs/manual/reference/operator/aggregation/lookup/)
11. [MongoDB manual — schema validation with JSON Schema](https://www.mongodb.com/docs/manual/core/schema-validation/specify-json-schema/)
12. [MongoDB manual — transactions](https://www.mongodb.com/docs/manual/core/transactions/)
13. [MongoDB manual — replication](https://www.mongodb.com/docs/manual/replication/)
14. [MongoDB manual — sharding](https://www.mongodb.com/docs/manual/sharding/)
15. [MongoDB manual — explain results](https://www.mongodb.com/docs/manual/reference/explain-results/)
16. [MongoDB manual — text indexes](https://www.mongodb.com/docs/manual/core/indexes/index-types/index-text/)
17. [MongoDB manual — change streams](https://www.mongodb.com/docs/manual/changestreams/)
18. [MongoDB manual — database profiler / slow queries](https://www.mongodb.com/docs/manual/tutorial/find-slow-queries-with-database-profiler/)
19. [MongoDB manual — backup and restore tools](https://www.mongodb.com/docs/manual/tutorial/backup-and-restore-tools/)
20. [MongoDB manual — users and roles](https://www.mongodb.com/docs/manual/core/security-users/)
21. [MongoDB manual — create collections and time-series options](https://www.mongodb.com/docs/manual/reference/method/db.createcollection/)

---

## Final advice

For a case-study practical, the marks usually come from matching the question's entities and requirements, writing syntactically correct commands, inserting data that makes the queries meaningful, and explaining the design. Do not attempt to memorize the entire file line-for-line. Memorize the reusable patterns: **CRUD → filters → arrays/nested fields → aggregation → indexes + explain → lookup → transaction/replication/sharding/validation/change stream**. Then adapt them to the case study in front of you.
