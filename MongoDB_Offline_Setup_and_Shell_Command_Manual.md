# MongoDB Offline Setup & Shell Command Manual

**For:** Advanced Database practical/case-study examination — Unit 2 and Unit 3  
**Level:** Beginner (assumes you have never used MongoDB)  
**Primary shell:** `mongosh` (MongoDB Shell)  
**Primary operating system instructions:** Windows 10/11  
**Reference case study:** Hospital Management System (`HospitalDB`) supplied with the exam preparation material

> **Purpose:** This manual is designed to be saved locally and used without an internet connection. Install and test the software before the examination. During the exam, use the command templates and replace collection names, field names, values, and database names with those in the question.

---

# 0. Read this first — important facts

## 0.1 MongoDB is not SQL

MongoDB is a document database. It stores BSON documents inside collections. You use JavaScript-like commands in `mongosh`.

| Relational database term | MongoDB term |
|---|---|
| Database | Database |
| Table | Collection |
| Row / record | Document |
| Column | Field |
| Primary key | `_id` (created automatically if omitted) |
| SQL query | MongoDB query document / aggregation pipeline |
| Join | Usually `$lookup`; sometimes avoid joins through embedding |

Example document:

```javascript
{
  patient_id: "P101",
  name: "Rahul Sharma",
  age: 35,
  city: "Delhi",
  medical_history: ["Diabetes", "Hypertension"]
}
```

## 0.2 There is no universal MongoDB username or password

A new local MongoDB Community Server installation often allows a local connection without a username/password when access control has not been enabled. MongoDB does **not** provide a universal default `admin/admin` login.

- **No authentication configured:** connect using `mongosh` or `mongosh "mongodb://127.0.0.1:27017"`.
- **Authentication enabled:** you must use a user that an administrator created, with the correct authentication database and roles.
- **Exam machine:** the instructor/lab may already have configured users. Use credentials issued by the lab. Do not assume the example credentials in this manual will work on another computer.

### Lab-only example credentials (only if you create them yourself)

| Purpose | Username | Example password | Authentication database |
|---|---|---|---|
| Administrator | `examAdmin` | `ExamLab_Admin_2026!` | `admin` |
| Hospital application user | `hospitalApp` | `ExamLab_App_2026!` | `HospitalDB` |

These are examples for a disposable local practice machine only. Do not reuse them for real accounts or production systems. Prefer `passwordPrompt()` so the password is not written into shell history.

## 0.3 Understand the three programs

| Program | What it does | Typical command |
|---|---|---|
| `mongod` | Database server process; stores and serves data | `mongod --version` |
| `mongosh` | Interactive shell used to issue MongoDB commands | `mongosh` |
| MongoDB Compass | Optional graphical interface for browsing databases | Open Compass from Start Menu |
| Database Tools | Separate utilities for backup/import/export | `mongodump --version` |

Installing the server does not necessarily install `mongosh` or Database Tools. Check each program separately.

## 0.4 Which parts work on a normal standalone server?

| Feature | Standalone MongoDB | Replica set / sharded cluster |
|---|---:|---:|
| CRUD, filters, projection, sort, limit | Yes | Yes |
| Aggregation, `$lookup`, indexes, validation | Yes | Yes |
| Text indexes and text search | Yes | Yes |
| `explain()`, profiler, server statistics | Yes | Yes |
| Multi-document transactions | No | Yes, with supported configuration |
| Change streams | No | Yes |
| Primary/secondary replication | No | Yes — replica set |
| Sharding | No | Yes — sharded cluster |

**Exam strategy:** complete database design, CRUD, queries, aggregation, indexes, validation, and explain first. If the question asks for transactions/change streams/replication, check whether a replica set is available. If not, write the correct setup/command and clearly state the requirement instead of wasting the entire exam trying to convert a locked lab server.

---

# 1. Install and prepare MongoDB before the exam (Windows 10/11)

## 1.1 What you should have installed

Install these components while you still have internet access:

1. MongoDB Community Server (the database server).
2. MongoDB Shell (`mongosh`).
3. Optional: MongoDB Compass (GUI; not required if you know the shell).
4. Optional but recommended: MongoDB Database Tools (`mongodump`, `mongorestore`, `mongoimport`, `mongoexport`).

Official download/documentation pages:

- Community Server: <https://www.mongodb.com/try/download/community>
- `mongosh`: <https://www.mongodb.com/try/download/shell>
- Compass: <https://www.mongodb.com/try/download/compass>
- Database Tools: <https://www.mongodb.com/try/download/database-tools>

Save the installers in a folder such as `C:\MongoDB-Offline-Installers`. If the exam computer will be offline, the installers must already be on that computer or made available through an instructor-approved offline drive/network share. You cannot download missing software during an offline exam.

## 1.2 Install MongoDB Community Server

1. Run the MongoDB Community Server `.msi` installer.
2. Choose **Complete** installation unless your lab instructions say otherwise.
3. Select **Install MongoD as a Service**. The service is commonly named `MongoDB`.
4. Keep the default port `27017` unless the lab specifies another port.
5. Keep the bind address local (`127.0.0.1`) for a single-computer practice setup. Do not expose a database to a public network.
6. Compass is optional. You can install it if you want a visual browser.
7. Finish the installation.

Typical server executable folder (the version folder will differ):

```text
C:\Program Files\MongoDB\Server\<version>\bin
```

If you are asked to choose an exact version, use the version approved by your instructor/lab. Do not mix a very old server with an unrelated shell version. Check the official compatibility information for the installed version.

## 1.3 Install `mongosh` separately

1. Download the Windows 64-bit MSI for MongoDB Shell.
2. Run the installer.
3. Allow it to add `mongosh` to `PATH` if the installer offers that option.
4. Close and reopen Command Prompt or PowerShell.

Verify:

```powershell
mongosh --version
```

If Windows says `'mongosh' is not recognized`, either reopen the terminal (PATH changes are not visible in an already-open terminal) or add the folder containing `mongosh.exe` to the Windows `PATH` environment variable.

## 1.4 Install Database Tools (optional but useful)

These are separate command-line programs. They are needed for dump/restore and JSON/CSV import/export.

1. Download the Windows x86_64 ZIP from the Database Tools page.
2. Extract it.
3. Open its `bin` folder.
4. Add that `bin` folder to `PATH`, or remember its full location.
5. Open a new PowerShell window.

Verify:

```powershell
mongodump --version
mongorestore --version
mongoimport --version
mongoexport --version
```

If these commands are not recognized, the tools may not be installed or their `bin` folder is not in `PATH`.

## 1.5 Verify the installation

Open **PowerShell** or **Command Prompt**. Run:

```powershell
mongod --version
mongosh --version
```

If both commands show version information, the server executable and shell are present. Next, start the database service.

## 1.6 Start, stop, restart, and inspect the Windows service

Run these service commands in **an Administrator Command Prompt/PowerShell** when required.

```powershell
# Start MongoDB service
net start MongoDB

# Stop MongoDB service
net stop MongoDB

# Inspect service state
sc query MongoDB
```

Alternative GUI method:

1. Press `Win + R`.
2. Type `services.msc` and press Enter.
3. Find the service named **MongoDB**.
4. Right-click → Start, Stop, or Restart.

A successful server startup normally means it is listening on port `27017`. The exact log location depends on the installation/configuration.

## 1.7 Connect to the local server

After the service is running, open a normal terminal and run:

```powershell
mongosh
```

or explicitly specify the local connection:

```powershell
mongosh "mongodb://127.0.0.1:27017"
```

If the shell connects, you will see a prompt similar to:

```text
test>
```

This means you are inside the MongoDB shell. Commands such as `use`, `show dbs`, and `db.collection.find()` are now valid.

Exit the shell:

```javascript
exit
```

**Important:** `net start MongoDB` is a Windows terminal command. `use HospitalDB` is a `mongosh` command. Do not run them in the wrong place.

## 1.8 Common installation paths and commands

| Need | Windows command / location |
|---|---|
| Server version | `mongod --version` |
| Shell version | `mongosh --version` |
| Connect | `mongosh` |
| Service start | `net start MongoDB` |
| Service stop | `net stop MongoDB` |
| Service status | `sc query MongoDB` |
| Services GUI | `services.msc` |
| Server config | `C:\Program Files\MongoDB\Server\<version>\bin\mongod.cfg` |
| Server binaries | `C:\Program Files\MongoDB\Server\<version>\bin` |

---

# 2. MongoDB credentials and authentication — beginner walkthrough

## 2.1 Connect before authentication is enabled

If you have a fresh local install with authorization disabled:

```powershell
mongosh
```

No username or password is normally required for that local setup.

## 2.2 Create the first administrator user

Do this only on your own local practice installation, not on a shared exam database unless you have permission.

Connect locally while no users exist and access control is still disabled:

```javascript
use admin

db.createUser({
  user: "examAdmin",
  pwd: passwordPrompt(),
  roles: [ { role: "root", db: "admin" } ]
})
```

`passwordPrompt()` asks you for the password interactively. Enter the example password from Section 0.2 or, preferably, a new strong practice password. The password is not printed in the command.

**Alternate situation:** If the server already has `security.authorization: enabled` but no users or roles have ever been created, MongoDB's *localhost exception* allows a local connection to create the first user. The first user must be able to manage users (for example, the `root` role shown here). This exception closes after the first user/role is created. If users already exist, it will not let you bypass authentication.

`root` is a powerful administrative role. It is appropriate for a local practice administrator, not for an application account.

## 2.3 Enable authentication in the server configuration

1. Stop the service:

```powershell
net stop MongoDB
```

2. Open the server config file `mongod.cfg` as Administrator. Common location:

```text
C:\Program Files\MongoDB\Server\<version>\bin\mongod.cfg
```

3. Preserve the existing settings. Add the following YAML section at the correct indentation level (do not paste a second duplicate `security:` key if one already exists):

```yaml
security:
  authorization: enabled
```

4. Save the file.
5. Start the service again:

```powershell
net start MongoDB
```

6. Connect using the administrator account:

```powershell
mongosh -u examAdmin --authenticationDatabase admin --password
```

The shell prompts you for the password.

**YAML warning:** indentation matters. Use spaces, not tabs. Keep the existing `storage`, `systemLog`, `net`, and `processManagement` sections intact.

## 2.4 Create a limited application user

After connecting as `examAdmin`:

```javascript
use HospitalDB

db.createUser({
  user: "hospitalApp",
  pwd: passwordPrompt(),
  roles: [ { role: "readWrite", db: "HospitalDB" } ]
})
```

This account can read and write in `HospitalDB`, but it does not receive full administrative privileges.

Connect directly as the application user:

```powershell
mongosh "mongodb://127.0.0.1:27017/HospitalDB" -u hospitalApp --authenticationDatabase HospitalDB --password
```

## 2.5 Important user and role commands

Run these inside `mongosh` while logged in as an administrator with the appropriate privileges.

```javascript
// Show users in the current database
db.getUsers()

// Show roles and privileges for current database
db.getRoles({ showPrivileges: true })

// Change a user's password (will prompt)
db.changeUserPassword("hospitalApp", passwordPrompt())

// Add another role to a user
db.grantRolesToUser("hospitalApp", [ { role: "read", db: "HospitalDB" } ])

// Remove a role from a user
db.revokeRolesFromUser("hospitalApp", [ { role: "read", db: "HospitalDB" } ])

// Modify a user
db.updateUser("hospitalApp", {
  roles: [ { role: "readWrite", db: "HospitalDB" } ]
})

// Delete a user
db.dropUser("hospitalApp")
```

Common built-in roles:

| Role | Meaning |
|---|---|
| `read` | Read data in the specified database |
| `readWrite` | Read and write data in the specified database |
| `dbAdmin` | Database administration operations in the specified database |
| `userAdmin` | Manage users and roles in the specified database |
| `readAnyDatabase` | Read data across databases (administrative role) |
| `readWriteAnyDatabase` | Read/write across databases (administrative role) |
| `userAdminAnyDatabase` | Manage users across databases (administrative role) |
| `root` | Broad administrative privileges |

## 2.6 Authentication syntax to memorize

```powershell
# URI style; asks for password
mongosh "mongodb://localhost:27017/HospitalDB" -u hospitalApp --authenticationDatabase HospitalDB --password

# Explicit admin authentication database
mongosh --host 127.0.0.1 --port 27017 --username examAdmin --authenticationDatabase admin --password
```

The authentication database is the database in which the user was created. It is not necessarily the database whose data you are accessing.

## 2.7 If you do not need authentication for the exam

Do not spend exam time enabling security if the question only asks for CRUD/aggregation and the lab server is already running. Use the lab credentials provided by the instructor, or use the local no-auth connection if that is the approved lab configuration.

---

# 3. First 15 MongoDB shell commands — absolute basics

Run these only after the `mongosh` prompt appears.

```javascript
// 1. Show all databases
show dbs

// 2. Select a database (it may not appear in show dbs until data is written)
use HospitalDB

// 3. Print the current database
db

// 4. Show collections in current database
show collections

// 5. Create a collection
db.createCollection("patients")

// 6. Insert one document
db.patients.insertOne({ patient_id: "P101", name: "Rahul Sharma", age: 35 })

// 7. Insert many documents
db.patients.insertMany([
  { patient_id: "P102", name: "Neha Verma", age: 42 },
  { patient_id: "P103", name: "Aman Khan", age: 28 }
])

// 8. Display all documents
db.patients.find()

// 9. Display one matching document
db.patients.findOne({ patient_id: "P101" })

// 10. Count documents
db.patients.countDocuments({})

// 11. Get distinct values
db.patients.distinct("city")

// 12. Rename a collection
db.patients.renameCollection("patient_records")

// 13. Delete a collection
db.patient_records.drop()

// 14. Delete the current database (DANGEROUS)
db.dropDatabase()

// 15. Show shell help
help
```

**Do not run `dropDatabase()` or `drop()` unless the question explicitly asks for deletion.**

---

# 4. The universal case-study workflow

When a new case study is handed to you, follow this exact sequence. Replace the example names with the case-study names.

1. Read the entities and underline nouns: patient, doctor, order, product, customer, sensor, book, member, user, post.
2. Create a database name that matches the question.
3. Make a collection for each major independently queried entity.
4. Decide what data should be embedded and what should be referenced.
5. Insert enough sample documents to demonstrate every operation.
6. Perform insert, find, update, delete.
7. Write filter queries and projection/sort/limit.
8. Write aggregation pipelines.
9. Create indexes and show `explain("executionStats")`.
10. Add text search, validation, `$lookup`, or transactions if asked.
11. Add replication/change streams/sharding only when the setup supports them; otherwise explain the infrastructure requirement.
12. Verify the results using `find()`, `countDocuments()`, `getIndexes()`, `explain()`, `rs.status()`, or `sh.status()`.

## Universal starter template

```javascript
// Choose database
use CaseStudyDB

// Create collections
 db.createCollection("entity1")
 db.createCollection("entity2")

// Insert sample data
 db.entity1.insertMany([
   { _id: "E101", name: "Sample One", status: "Active", createdAt: new Date() },
   { _id: "E102", name: "Sample Two", status: "Pending", createdAt: new Date() }
 ])

// Read
 db.entity1.find({ status: "Active" })

// Update
 db.entity1.updateOne(
   { _id: "E101" },
   { $set: { status: "Completed" } }
 )

// Delete
 db.entity1.deleteOne({ _id: "E102" })

// Aggregate
 db.entity1.aggregate([
   { $match: { status: "Completed" } },
   { $group: { _id: "$category", total: { $sum: 1 } } },
   { $sort: { total: -1 } }
 ])

// Index and performance
 db.entity1.createIndex({ status: 1 })
 db.entity1.find({ status: "Completed" }).explain("executionStats")
```

The extra spaces at the start of lines are harmless in the shell. Use exact field names and data types from your own schema.

---

# 5. Full HospitalDB preparation dataset

The uploaded case study names these collections: `patients`, `doctors`, `appointments`, `medical_records`, `prescriptions`, `billing`, and `departments`. The following seed data is a practice dataset that matches that case-study style. It is not claimed to be the only correct schema.

## 5.1 Select database and create collections

```javascript
use HospitalDB

db.createCollection("patients")
db.createCollection("doctors")
db.createCollection("appointments")
db.createCollection("medical_records")
db.createCollection("prescriptions")
db.createCollection("billing")
db.createCollection("departments")
```

If the collection already exists, MongoDB will report that it already exists. That is not a reason to drop it. You can check with:

```javascript
show collections
```

## 5.2 Insert 10 patients

```javascript
db.patients.insertMany([
  { patient_id: "P101", name: "Rahul Sharma", age: 35, gender: "Male", city: "Delhi", contact: "9876543210", medical_history: ["Diabetes", "Hypertension"], registered_date: ISODate("2026-01-10T00:00:00Z") },
  { patient_id: "P102", name: "Neha Verma", age: 42, gender: "Female", city: "Noida", contact: "9876543211", medical_history: ["Asthma"], registered_date: ISODate("2026-02-12T00:00:00Z") },
  { patient_id: "P103", name: "Aman Khan", age: 28, gender: "Male", city: "Delhi", contact: "9876543212", medical_history: ["Migraine"], registered_date: ISODate("2026-03-15T00:00:00Z") },
  { patient_id: "P104", name: "Priya Singh", age: 51, gender: "Female", city: "Ghaziabad", contact: "9876543213", medical_history: ["Diabetes", "Heart Disease"], registered_date: ISODate("2026-04-05T00:00:00Z") },
  { patient_id: "P105", name: "Karan Mehta", age: 46, gender: "Male", city: "Delhi", contact: "9876543214", medical_history: ["Hypertension"], registered_date: ISODate("2026-04-20T00:00:00Z") },
  { patient_id: "P106", name: "Aisha Ali", age: 31, gender: "Female", city: "Lucknow", contact: "9876543215", medical_history: ["Anemia"], registered_date: ISODate("2026-05-11T00:00:00Z") },
  { patient_id: "P107", name: "Rohan Gupta", age: 60, gender: "Male", city: "Noida", contact: "9876543216", medical_history: ["Diabetes", "Hypertension"], registered_date: ISODate("2026-06-01T00:00:00Z") },
  { patient_id: "P108", name: "Simran Kaur", age: 24, gender: "Female", city: "Delhi", contact: "9876543217", medical_history: [], registered_date: ISODate("2026-06-18T00:00:00Z") },
  { patient_id: "P109", name: "Dev Patel", age: 44, gender: "Male", city: "Jaipur", contact: "9876543218", medical_history: ["Asthma", "Allergy"], registered_date: ISODate("2026-07-02T00:00:00Z") },
  { patient_id: "P110", name: "Meera Joshi", age: 55, gender: "Female", city: "Ghaziabad", contact: "9876543219", medical_history: ["Heart Disease", "Diabetes"], registered_date: ISODate("2026-07-15T00:00:00Z") }
])
```

## 5.3 Insert doctors

```javascript
db.doctors.insertMany([
  { doctor_id: "D101", name: "Dr. Amit Verma", specialization: "Cardiology", experience: 12, consultation_fee: 800, department: "Cardiology" },
  { doctor_id: "D102", name: "Dr. Sanya Rao", specialization: "Neurology", experience: 8, consultation_fee: 700, department: "Neurology" },
  { doctor_id: "D103", name: "Dr. Vivek Singh", specialization: "General Medicine", experience: 15, consultation_fee: 500, department: "General Medicine" },
  { doctor_id: "D104", name: "Dr. Ritu Malhotra", specialization: "Pediatrics", experience: 10, consultation_fee: 600, department: "Pediatrics" },
  { doctor_id: "D105", name: "Dr. Arjun Mehta", specialization: "Cardiology", experience: 18, consultation_fee: 1000, department: "Cardiology" }
])
```

## 5.4 Insert appointments

```javascript
db.appointments.insertMany([
  { appointment_id: "A101", patient_id: "P101", doctor_id: "D101", appointment_date: ISODate("2026-11-20T09:00:00Z"), status: "Completed", consultation_fee: 800 },
  { appointment_id: "A102", patient_id: "P102", doctor_id: "D103", appointment_date: ISODate("2026-11-20T10:00:00Z"), status: "Completed", consultation_fee: 500 },
  { appointment_id: "A103", patient_id: "P103", doctor_id: "D102", appointment_date: ISODate("2026-11-21T09:30:00Z"), status: "Pending", consultation_fee: 700 },
  { appointment_id: "A104", patient_id: "P104", doctor_id: "D101", appointment_date: ISODate("2026-11-21T11:00:00Z"), status: "Completed", consultation_fee: 800 },
  { appointment_id: "A105", patient_id: "P105", doctor_id: "D105", appointment_date: ISODate("2026-11-22T12:00:00Z"), status: "Cancelled", consultation_fee: 1000 },
  { appointment_id: "A106", patient_id: "P106", doctor_id: "D104", appointment_date: ISODate("2026-11-22T13:00:00Z"), status: "Completed", consultation_fee: 600 },
  { appointment_id: "A107", patient_id: "P107", doctor_id: "D103", appointment_date: ISODate("2026-11-23T09:00:00Z"), status: "Pending", consultation_fee: 500 },
  { appointment_id: "A108", patient_id: "P108", doctor_id: "D101", appointment_date: ISODate("2026-11-23T10:00:00Z"), status: "Completed", consultation_fee: 800 },
  { appointment_id: "A109", patient_id: "P109", doctor_id: "D102", appointment_date: ISODate("2026-11-24T11:30:00Z"), status: "Completed", consultation_fee: 700 },
  { appointment_id: "A110", patient_id: "P110", doctor_id: "D105", appointment_date: ISODate("2026-11-25T14:00:00Z"), status: "Pending", consultation_fee: 1000 }
])
```

## 5.5 Insert medical records, prescriptions, billing, departments

```javascript
db.medical_records.insertMany([
  { record_id: "M101", patient_id: "P101", doctor_id: "D101", diagnosis: "Diabetes", notes: "Blood sugar monitoring advised", record_date: ISODate("2026-11-20T09:30:00Z") },
  { record_id: "M102", patient_id: "P104", doctor_id: "D101", diagnosis: "Heart Disease", notes: "ECG reviewed; follow-up required", record_date: ISODate("2026-11-21T11:30:00Z") },
  { record_id: "M103", patient_id: "P107", doctor_id: "D103", diagnosis: "Diabetes", notes: "Diet and medication review", record_date: ISODate("2026-11-23T09:30:00Z") },
  { record_id: "M104", patient_id: "P109", doctor_id: "D102", diagnosis: "Migraine", notes: "Headache management plan", record_date: ISODate("2026-11-24T12:00:00Z") },
  { record_id: "M105", patient_id: "P110", doctor_id: "D105", diagnosis: "Heart Disease", notes: "Cardiac review", record_date: ISODate("2026-11-25T14:30:00Z") }
])

db.prescriptions.insertMany([
  { prescription_id: "RX101", patient_id: "P101", doctor_id: "D101", medicines: [{ name: "Medicine A", dosage: "500mg", frequency: "Twice daily" }], issue_date: ISODate("2026-11-20T09:35:00Z") },
  { prescription_id: "RX102", patient_id: "P104", doctor_id: "D101", medicines: [{ name: "Medicine B", dosage: "10mg", frequency: "Once daily" }], issue_date: ISODate("2026-11-21T11:35:00Z") }
])

db.billing.insertMany([
  { invoice_id: "B101", patient_id: "P101", appointment_id: "A101", department: "Cardiology", amount: 800, payment_status: "Paid", payment_date: ISODate("2026-11-20T10:00:00Z") },
  { invoice_id: "B102", patient_id: "P102", appointment_id: "A102", department: "General Medicine", amount: 500, payment_status: "Paid", payment_date: ISODate("2026-11-20T11:00:00Z") },
  { invoice_id: "B103", patient_id: "P104", appointment_id: "A104", department: "Cardiology", amount: 800, payment_status: "Paid", payment_date: ISODate("2026-11-21T12:00:00Z") },
  { invoice_id: "B104", patient_id: "P106", appointment_id: "A106", department: "Pediatrics", amount: 600, payment_status: "Pending", payment_date: ISODate("2026-11-22T13:30:00Z") }
])

db.departments.insertMany([
  { department_id: "DEP01", name: "Cardiology", floor: 2, head_doctor_id: "D101" },
  { department_id: "DEP02", name: "Neurology", floor: 3, head_doctor_id: "D102" },
  { department_id: "DEP03", name: "General Medicine", floor: 1, head_doctor_id: "D103" },
  { department_id: "DEP04", name: "Pediatrics", floor: 4, head_doctor_id: "D104" }
])
```

## 5.6 Verify the practice data

```javascript
show collections

db.patients.countDocuments({})
db.doctors.countDocuments({})
db.appointments.countDocuments({})

db.patients.find()
db.doctors.find()
db.appointments.find()
```

`pretty()` formats the output for readability. If a shell version does not support a particular display helper, use `find()` directly.

**Avoid rerunning `insertMany()` blindly.** The sample uses MongoDB-generated `_id` values, so rerunning it will insert duplicates. For a clean reset, use a disposable practice database only:

```javascript
use HospitalDB
db.dropDatabase()
```

Then run the seed commands again. Never do this to real or shared exam data.

---

# 6. CRUD operations — every common form

CRUD means Create, Read, Update, Delete.

## 6.1 CREATE — insert documents

```javascript
// Insert one
db.patients.insertOne({
  patient_id: "P111",
  name: "Ankit Sinha",
  age: 39,
  city: "Delhi",
  medical_history: ["Asthma"]
})

// Insert multiple
db.patients.insertMany([
  { patient_id: "P112", name: "Isha Roy", age: 26, city: "Noida", medical_history: [] },
  { patient_id: "P113", name: "Kabir Das", age: 48, city: "Delhi", medical_history: ["Diabetes"] }
])
```

## 6.2 READ — find documents

```javascript
// Every patient
db.patients.find()

// One patient
db.patients.findOne({ patient_id: "P101" })

// Exact match
db.patients.find({ city: "Delhi" })

// Count all
db.patients.countDocuments({})

// Count matching
db.patients.countDocuments({ city: "Delhi" })
```

## 6.3 UPDATE — updateOne and updateMany

```javascript
// Update one patient's contact number
db.patients.updateOne(
  { patient_id: "P101" },
  { $set: { contact: "9999999999" } }
)

// Increase age by one
db.patients.updateOne(
  { patient_id: "P101" },
  { $inc: { age: 1 } }
)

// Update all patients in one city
db.patients.updateMany(
  { city: "Delhi" },
  { $set: { city_group: "NCR/Delhi" } }
)

// Update or insert (upsert)
db.patients.updateOne(
  { patient_id: "P999" },
  { $set: { name: "New Patient", age: 30, city: "Delhi" } },
  { upsert: true }
)
```

## 6.4 DELETE — deleteOne and deleteMany

```javascript
// Delete one cancelled appointment by ID
db.appointments.deleteOne({ appointment_id: "A105" })

// Delete every cancelled appointment
db.appointments.deleteMany({ status: "Cancelled" })

// Check deletion result using countDocuments/find
db.appointments.countDocuments({ status: "Cancelled" })
```

**Do not confuse these operations:**

- `deleteOne()` deletes one matching document.
- `deleteMany()` deletes all matching documents.
- `drop()` deletes an entire collection.
- `dropDatabase()` deletes the current database.

## 6.5 Replace a document

`replaceOne()` replaces the document body except for immutable `_id`. It is not the same as `$set`.

```javascript
db.patients.replaceOne(
  { patient_id: "P103" },
  {
    patient_id: "P103",
    name: "Aman Khan",
    age: 29,
    city: "Delhi",
    medical_history: ["Migraine"]
  }
)
```

## 6.6 Update operators you should recognize

```javascript
// Set or change a field
{ $set: { city: "Delhi" } }

// Remove a field
{ $unset: { temporary_field: "" } }

// Add/subtract from a numeric value
{ $inc: { age: 1, points: -2 } }

// Push an item into an array (duplicates allowed)
{ $push: { medical_history: "Allergy" } }

// Add to array only if not already present
{ $addToSet: { medical_history: "Diabetes" } }

// Remove matching array item(s)
{ $pull: { medical_history: "Asthma" } }

// Remove the final array item (1 = last, -1 = first)
{ $pop: { medical_history: 1 } }

// Rename a field
{ $rename: { contact: "phone" } }

// Multiply a numeric value
{ $mul: { consultation_fee: 1.10 } }
```

Use one update document containing the needed operators:

```javascript
db.patients.updateOne(
  { patient_id: "P101" },
  {
    $set: { city: "New Delhi" },
    $inc: { age: 1 },
    $addToSet: { medical_history: "Allergy" }
  }
)
```

## 6.7 `findOneAndUpdate` and return updated document

```javascript
db.patients.findOneAndUpdate(
  { patient_id: "P101" },
  { $set: { city: "Delhi NCR" } },
  { returnDocument: "after" }
)
```

---

# 7. Query operators — complete practical pattern collection

A query generally looks like:

```javascript
db.collection.find({ field: condition })
```

The curly-brace query is a filter. It is not SQL.

## 7.1 Comparison operators

| Operator | Meaning | Example |
|---|---|---|
| `$eq` | Equal | `{ age: { $eq: 35 } }` |
| `$ne` | Not equal | `{ city: { $ne: "Delhi" } }` |
| `$gt` | Greater than | `{ age: { $gt: 40 } }` |
| `$gte` | Greater than or equal | `{ age: { $gte: 40 } }` |
| `$lt` | Less than | `{ age: { $lt: 30 } }` |
| `$lte` | Less than or equal | `{ age: { $lte: 30 } }` |
| `$in` | Matches any value in an array | `{ city: { $in: ["Delhi", "Noida"] } }` |
| `$nin` | Matches none of the listed values | `{ city: { $nin: ["Delhi", "Noida"] } }` |

Examples:

```javascript
// Age greater than 40
db.patients.find({ age: { $gt: 40 } })

// Fee from 500 to 1000 inclusive
db.doctors.find({ consultation_fee: { $gte: 500, $lte: 1000 } })

// Specialization in a list
db.doctors.find({ specialization: { $in: ["Cardiology", "Neurology"] } })

// Exclude cancelled and pending appointments
db.appointments.find({ status: { $nin: ["Cancelled", "Pending"] } })
```

## 7.2 Logical operators

```javascript
// AND — both conditions must be true
db.patients.find({
  $and: [
    { age: { $gt: 30 } },
    { city: "Delhi" }
  ]
})

// OR — at least one condition must be true
db.patients.find({
  $or: [
    { city: "Delhi" },
    { age: { $gt: 50 } }
  ]
})

// NOR — neither condition should be true
db.patients.find({
  $nor: [
    { city: "Delhi" },
    { age: { $lt: 18 } }
  ]
})

// NOT — negate an operator condition
db.patients.find({ age: { $not: { $gt: 40 } } })
```

For ordinary AND conditions on different fields, MongoDB often allows the shorter form:

```javascript
db.patients.find({ age: { $gt: 30 }, city: "Delhi" })
```

## 7.3 Array operators

```javascript
// Array contains Diabetes
db.patients.find({ medical_history: "Diabetes" })

// Array contains both Diabetes and Hypertension
db.patients.find({ medical_history: { $all: ["Diabetes", "Hypertension"] } })

// Array has exactly two elements
db.patients.find({ medical_history: { $size: 2 } })

// Array contains at least one item matching condition
// Example schema: scores: [{ subject: "DBMS", marks: 85 }]
db.students.find({ scores: { $elemMatch: { subject: "DBMS", marks: { $gte: 80 } } } })

// Add an item without duplicates
db.patients.updateOne(
  { patient_id: "P108" },
  { $addToSet: { medical_history: "Asthma" } }
)

// Remove an item from array
db.patients.updateOne(
  { patient_id: "P101" },
  { $pull: { medical_history: "Hypertension" } }
)
```

`$all` means all listed values must be present. `$in` means at least one listed value matches. `$size` matches an exact array length, not a minimum.

## 7.4 Element/existence/type operators

```javascript
// Field exists
db.patients.find({ contact: { $exists: true } })

// Field does not exist
db.patients.find({ contact: { $exists: false } })

// Find fields with null (be aware missing fields may also match some null queries)
db.patients.find({ middle_name: null })

// Find numeric age values
db.patients.find({ age: { $type: "number" } })
```

## 7.5 Regular expression search

```javascript
// Name starts with R
db.patients.find({ name: { $regex: "^R" } })

// Name contains 'verma', case-insensitive
db.patients.find({ name: { $regex: "verma", $options: "i" } })

// City ends with 'abad'
db.patients.find({ city: { $regex: "abad$", $options: "i" } })
```

Regex quick guide:

| Pattern | Meaning |
|---|---|
| `^A` | Starts with A |
| `a$` | Ends with a |
| `verma` | Contains `verma` |
| `^Dr` | Starts with Dr |
| `.*` | Any characters (use carefully) |
| `$options: "i"` | Case-insensitive |

## 7.6 Query nested documents

Suppose a document is:

```javascript
{
  patient_id: "P201",
  address: { city: "Delhi", pin: "110001" }
}
```

Use dot notation:

```javascript
db.patients.find({ "address.city": "Delhi" })
db.patients.find({ "address.pin": "110001" })
```

The nested field path must be a string when it contains a dot.

## 7.7 Date-range queries

Store dates as BSON Date values (e.g. `ISODate(...)` or `new Date(...)`), not as arbitrary date strings.

```javascript
// Appointments from 20 Nov inclusive to 24 Nov exclusive
db.appointments.find({
  appointment_date: {
    $gte: ISODate("2026-11-20T00:00:00Z"),
    $lt: ISODate("2026-11-24T00:00:00Z")
  }
})

// Appointments on a particular UTC calendar day
db.appointments.find({
  appointment_date: {
    $gte: ISODate("2026-11-20T00:00:00Z"),
    $lt: ISODate("2026-11-21T00:00:00Z")
  }
})
```

Using `$lt` next-day midnight is often safer than guessing `23:59:59.999`.

## 7.8 Projection — choose fields to display

```javascript
// Show only name and city; hide _id
db.patients.find(
  { city: "Delhi" },
  { _id: 0, name: 1, city: 1 }
)

// Exclude contact field
db.patients.find(
  {},
  { contact: 0 }
)
```

Usually, do not mix inclusion and exclusion in the same projection, except for `_id`.

## 7.9 Sorting, limiting, skipping

```javascript
// Sort by age ascending (1)
db.patients.find().sort({ age: 1 })

// Sort by age descending (-1)
db.patients.find().sort({ age: -1 })

// Highest 5 consultation fees
db.doctors.find().sort({ consultation_fee: -1 }).limit(5)

// Pagination — skip first 5, return next 5
db.patients.find().sort({ patient_id: 1 }).skip(5).limit(5)
```

Remember: `1` = ascending, `-1` = descending.

## 7.11 Cursor handling (the syllabus explicitly mentions cursors)

`find()` returns a cursor. A cursor lets the shell process results without needing to print every document at once.

```javascript
// Store a cursor in a variable
const patientCursor = db.patients.find({ city: "Delhi" })

// Check whether another result exists
patientCursor.hasNext()

// Read the next document
patientCursor.next()

// Iterate over results
db.patients.find({ city: "Delhi" }).forEach(doc => printjson(doc))

// Convert a small result set to a JavaScript array
const patientArray = db.patients.find({ city: "Delhi" }).toArray()

// Limit cursor batch size (does not mean total result limit)
db.patients.find().batchSize(100)
```

Use `toArray()` only when the result set is small enough to fit comfortably in shell memory. For large datasets, iterate the cursor. In the interactive shell, MongoDB may show a `Type "it" for more` prompt when a result has more output.

## 7.10 Chaining order template

```javascript
db.patients
  .find({ city: "Delhi", age: { $gte: 30 } }, { _id: 0, name: 1, age: 1 })
  .sort({ age: -1 })
  .skip(0)
  .limit(10)
```

---

# 8. BSON, arrays, nested documents, and schema design

## 8.1 Common BSON data types

| Type | Example | Use |
|---|---|---|
| String | `name: "Rahul"` | Text |
| Integer/Number | `age: 35` | Counts/age |
| Double | `temperature: 28.5` | Numeric readings where floating precision is acceptable |
| Decimal128 | `price: NumberDecimal("499.99")` | Exact decimal-style monetary values |
| Boolean | `active: true` | True/false |
| Date | `createdAt: new Date()` | Dates/times |
| ObjectId | `_id: ObjectId()` | Document identifier |
| Array | `tags: ["A", "B"]` | Multiple values |
| Object/document | `address: { city: "Delhi" }` | Nested structured values |
| Null | `middleName: null` | Explicit no value |

Examples:

```javascript
db.demo.insertOne({
  title: "Example",
  quantity: 10,
  price: NumberDecimal("249.50"),
  active: true,
  createdAt: new Date(),
  tags: ["database", "mongodb"],
  address: { city: "Delhi", pin: "110001" }
})
```

## 8.2 Automatic `_id`

If you omit `_id`, MongoDB generates an `ObjectId` automatically.

```javascript
db.demo.insertOne({ name: "A" })
db.demo.findOne()
```

You may also use your own business identifier such as `patient_id: "P101"`, but `_id` still exists unless you explicitly choose it as `_id`.

## 8.3 Embedding vs referencing

### Embed when

- Related data is normally read together.
- The related data is small and bounded.
- The child data belongs strongly to the parent.
- One document update can keep the related group consistent.

Example — embed address and small contact details in a patient:

```javascript
{
  patient_id: "P101",
  name: "Rahul Sharma",
  address: { city: "Delhi", pin: "110001" },
  emergency_contacts: [
    { name: "Ravi", phone: "9999999999", relation: "Brother" }
  ]
}
```

### Reference when

- Related data is large or unbounded.
- The child is independently queried/updated.
- Many documents share the same entity.
- Embedding would cause duplication or document growth.

Example — appointments reference patient and doctor identifiers:

```javascript
// patients
{ patient_id: "P101", name: "Rahul Sharma" }

// doctors
{ doctor_id: "D101", name: "Dr. Amit Verma" }

// appointments
{ appointment_id: "A101", patient_id: "P101", doctor_id: "D101" }
```

### What to write in a design answer

> Patient profile details are embedded when they are small and usually read with the patient. Appointments and doctors are kept in separate collections and referenced by identifiers because they are independently queried and one patient/doctor can have many appointments. This avoids unbounded arrays and unnecessary duplication.

## 8.4 Common data modeling patterns

| Pattern | When useful | Example |
|---|---|---|
| Embedded document | Read child with parent | Address inside patient |
| Reference | Independent related entity | `doctor_id` in appointment |
| Attribute pattern | Many similar optional attributes | Product attributes such as color, size, material |
| Bucket pattern | Many time-series readings | Sensor readings grouped by device/time window |
| Computed pattern | Repeated expensive totals | Store `totalOrders` or `averageRating` and refresh it reliably |
| Subset pattern | Frequently used subset of large data | Latest 10 reviews embedded, all reviews separate |
| Polymorphic pattern | Similar entities with different optional fields | Different product types in one products collection |

## 8.5 Useful array and nested-document updates

```javascript
// Add a new embedded object
db.patients.updateOne(
  { patient_id: "P101" },
  { $push: { visits: { date: new Date(), reason: "Follow-up" } } }
)

// Update a nested field
db.patients.updateOne(
  { patient_id: "P101" },
  { $set: { "address.city": "New Delhi" } }
)

// Update an element in an array using arrayFilters
db.students.updateOne(
  { student_id: "S101" },
  { $set: { "scores.$[item].marks": 95 } },
  { arrayFilters: [ { "item.subject": "DBMS" } ] }
)
```

---

# 9. Aggregation framework — templates for case studies

## 9.1 What is aggregation?

Aggregation processes documents through a sequence of stages called a pipeline. Each stage receives documents from the previous stage and passes transformed/filtered/grouped documents to the next stage.

Basic form:

```javascript
db.collection.aggregate([
  { $match: { field: "value" } },
  { $group: { _id: "$category", total: { $sum: 1 } } },
  { $sort: { total: -1 } }
])
```

A field path in an expression is written as `"$fieldName"`. A literal string does not start with `$`.

## 9.2 Aggregation stages to memorize

| Stage | Purpose |
|---|---|
| `$match` | Filter documents; similar to `find` |
| `$project` | Include, exclude, or calculate output fields |
| `$group` | Group by a key and calculate totals/statistics |
| `$sort` | Sort results |
| `$limit` | Limit number of output documents |
| `$skip` | Skip output documents |
| `$unwind` | Turn each array element into a separate document |
| `$lookup` | Join with another collection (left outer join style) |
| `$count` | Count documents remaining in pipeline |
| `$addFields` / `$set` | Add or compute fields |
| `$unset` | Remove fields from pipeline output |
| `$sortByCount` | Group by an expression and sort counts descending |
| `$facet` | Run multiple sub-pipelines on the same input |
| `$bucket` | Group numeric values into ranges |
| `$out` / `$merge` | Write results to a collection (use carefully) |

## 9.3 Accumulators inside `$group`

| Accumulator | Purpose |
|---|---|
| `$sum: 1` | Count documents in each group |
| `$sum: "$amount"` | Sum a field |
| `$avg: "$amount"` | Average |
| `$max: "$amount"` | Maximum |
| `$min: "$amount"` | Minimum |
| `$push: "$name"` | Collect all values into array (duplicates allowed) |
| `$addToSet: "$name"` | Collect distinct values into array |
| `$first: "$field"` | First value in group input order |
| `$last: "$field"` | Last value in group input order |

Use a preceding `$sort` if `$first`/`$last` must have a meaningful ordering.

## 9.4 Count patients in each city

```javascript
db.patients.aggregate([
  { $group: { _id: "$city", totalPatients: { $sum: 1 } } },
  { $sort: { totalPatients: -1 } }
])
```

## 9.5 Count appointments handled by each doctor

```javascript
db.appointments.aggregate([
  { $group: { _id: "$doctor_id", totalAppointments: { $sum: 1 } } },
  { $sort: { totalAppointments: -1 } }
])
```

Include doctor names with `$lookup` (see Section 9.12).

## 9.6 Department-wise revenue

```javascript
db.billing.aggregate([
  { $match: { payment_status: "Paid" } },
  { $group: {
      _id: "$department",
      totalRevenue: { $sum: "$amount" },
      invoiceCount: { $sum: 1 }
  } },
  { $sort: { totalRevenue: -1 } }
])
```

If the case study defines revenue in a different collection or field, use that collection/field. State whether unpaid/pending invoices are included.

## 9.7 Average consultation fee per specialization

```javascript
db.doctors.aggregate([
  { $group: {
      _id: "$specialization",
      averageFee: { $avg: "$consultation_fee" },
      doctorCount: { $sum: 1 }
  } },
  { $sort: { averageFee: -1 } }
])
```

## 9.8 Most frequently diagnosed condition

```javascript
db.medical_records.aggregate([
  { $group: { _id: "$diagnosis", occurrences: { $sum: 1 } } },
  { $sort: { occurrences: -1 } },
  { $limit: 1 }
])
```

If the diagnosis is stored in an array, use `$unwind` first.

## 9.9 Top five doctors by completed appointments

```javascript
db.appointments.aggregate([
  { $match: { status: "Completed" } },
  { $group: { _id: "$doctor_id", completedAppointments: { $sum: 1 } } },
  { $sort: { completedAppointments: -1 } },
  { $limit: 5 }
])
```

## 9.10 Daily appointment count

```javascript
db.appointments.aggregate([
  { $group: {
      _id: {
        $dateToString: { format: "%Y-%m-%d", date: "$appointment_date" }
      },
      totalAppointments: { $sum: 1 }
  } },
  { $sort: { _id: 1 } }
])
```

## 9.11 Monthly appointment count

```javascript
db.appointments.aggregate([
  { $group: {
      _id: {
        $dateToString: { format: "%Y-%m", date: "$appointment_date" }
      },
      totalAppointments: { $sum: 1 }
  } },
  { $sort: { _id: 1 } }
])
```

## 9.12 Join patients with appointments using `$lookup`

```javascript
db.patients.aggregate([
  {
    $lookup: {
      from: "appointments",
      localField: "patient_id",
      foreignField: "patient_id",
      as: "patient_appointments"
    }
  },
  {
    $project: {
      _id: 0,
      patient_id: 1,
      name: 1,
      patient_appointments: 1
    }
  }
])
```

`from` is the other collection's name, `localField` is the field from the current collection, and `foreignField` is the matching field in the other collection. `$lookup` creates an array in `as`.

## 9.13 Join then unwind to get one row per appointment

```javascript
db.appointments.aggregate([
  {
    $lookup: {
      from: "patients",
      localField: "patient_id",
      foreignField: "patient_id",
      as: "patient"
    }
  },
  { $unwind: "$patient" },
  {
    $project: {
      _id: 0,
      appointment_id: 1,
      appointment_date: 1,
      status: 1,
      patient_name: "$patient.name"
    }
  }
])
```

By default `$unwind` drops documents where the array is empty. To preserve them:

```javascript
{ $unwind: { path: "$patient", preserveNullAndEmptyArrays: true } }
```

## 9.14 Flatten conditions array and count common conditions

```javascript
db.patients.aggregate([
  { $unwind: "$medical_history" },
  { $group: { _id: "$medical_history", patientCount: { $sum: 1 } } },
  { $sort: { patientCount: -1 } }
])
```

## 9.15 `$project` with calculated values

```javascript
db.billing.aggregate([
  {
    $project: {
      _id: 0,
      invoice_id: 1,
      amount: 1,
      tax: { $multiply: ["$amount", 0.18] },
      totalWithTax: { $multiply: ["$amount", 1.18] }
    }
  }
])
```

## 9.16 Pending vs completed appointment count

```javascript
db.appointments.aggregate([
  { $group: { _id: "$status", total: { $sum: 1 } } },
  { $sort: { total: -1 } }
])
```

## 9.17 Group by multiple fields

```javascript
db.appointments.aggregate([
  { $group: {
      _id: { doctor: "$doctor_id", status: "$status" },
      total: { $sum: 1 }
  } },
  { $sort: { "_id.doctor": 1, "_id.status": 1 } }
])
```

## 9.18 `$count` stage

```javascript
db.appointments.aggregate([
  { $match: { status: "Completed" } },
  { $count: "completedCount" }
])
```

If no documents match, `$count` produces no output document.

## 9.19 Top cities by patient count using `$sortByCount`

```javascript
db.patients.aggregate([
  { $sortByCount: "$city" },
  { $limit: 5 }
])
```

## 9.20 Bucket ages into ranges

```javascript
db.patients.aggregate([
  {
    $bucket: {
      groupBy: "$age",
      boundaries: [0, 18, 30, 45, 60, 120],
      default: "Other",
      output: {
        patientCount: { $sum: 1 },
        names: { $push: "$name" }
      }
    }
  }
])
```

## 9.21 `$facet` — multiple analytics in one request

```javascript
db.appointments.aggregate([
  {
    $facet: {
      byStatus: [
        { $group: { _id: "$status", total: { $sum: 1 } } }
      ],
      byDoctor: [
        { $group: { _id: "$doctor_id", total: { $sum: 1 } } },
        { $sort: { total: -1 } },
        { $limit: 5 }
      ],
      latest: [
        { $sort: { appointment_date: -1 } },
        { $limit: 3 }
      ]
    }
  }
])
```

---

# 10. Indexing and performance optimization

## 10.1 What is an index?

An index is a data structure that helps MongoDB locate matching documents without scanning every document in a collection. Indexes can improve reads, but they consume storage and add overhead to inserts/updates/deletes because index entries must also be maintained.

## 10.2 Create and inspect indexes

```javascript
// Single-field ascending index
db.patients.createIndex({ patient_id: 1 })

// Descending index
db.patients.createIndex({ age: -1 })

// List indexes
db.patients.getIndexes()

// Remove one index by name
db.patients.dropIndex("age_-1")

// Remove all indexes except the mandatory _id index
db.patients.dropIndexes()
```

MongoDB creates an index on `_id` automatically.

## 10.3 Common index types

| Index type | Example | Use |
|---|---|---|
| Single-field | `{ age: 1 }` | Queries by one field |
| Compound | `{ doctor_id: 1, appointment_date: 1 }` | Queries using a combination/prefix of fields |
| Multikey | `{ medical_history: 1 }` | Index an array field |
| Text | `{ diagnosis: "text", notes: "text" }` | Text search |
| Unique | `{ patient_id: 1 }` with `{ unique: true }` | Prevent duplicate values |
| TTL | `{ createdAt: 1 }` with `expireAfterSeconds` | Automatically expire eligible documents |
| Hashed | `{ patient_id: "hashed" }` | Hashed shard-key pattern / equality distribution |
| Geospatial | `2dsphere` | Geographic location queries |

## 10.4 Unique index

```javascript
db.patients.createIndex({ patient_id: 1 }, { unique: true })
```

If duplicates already exist, creation fails. Check/clean duplicates first. A unique index enforces uniqueness at the database level.

## 10.5 Compound index

For appointments frequently found by doctor and date:

```javascript
db.appointments.createIndex({ doctor_id: 1, appointment_date: 1 })
```

Example query:

```javascript
db.appointments.find({
  doctor_id: "D101",
  appointment_date: { $gte: ISODate("2026-11-20T00:00:00Z") }
})
```

**Field order matters.** A compound index on `{ doctor_id: 1, appointment_date: 1 }` is most directly useful for queries on `doctor_id` alone or on both fields. It is not generally equivalent to an index whose leading field is `appointment_date`.

## 10.6 Multikey index for arrays

```javascript
db.patients.createIndex({ medical_history: 1 })

db.patients.find({ medical_history: "Diabetes" })
```

MongoDB automatically treats an index on an array field as a multikey index.

## 10.7 Text index

Only one text index is allowed per collection, but it can cover multiple fields:

```javascript
db.medical_records.createIndex({ diagnosis: "text", notes: "text" })

db.medical_records.find({ $text: { $search: "blood sugar" } })
```

Use text search only after creating a text index. For a relevance score:

```javascript
db.medical_records.find(
  { $text: { $search: "blood sugar" } },
  { score: { $meta: "textScore" }, diagnosis: 1, notes: 1 }
).sort({ score: { $meta: "textScore" } })
```

## 10.8 TTL index

Example: remove session documents 3600 seconds after `expiresAt`:

```javascript
db.sessions.createIndex(
  { expiresAt: 1 },
  { expireAfterSeconds: 0 }
)
```

TTL indexes are for automatic expiry, not for exact real-time deletion at a specific millisecond. MongoDB's TTL monitor processes expiration in the background.

## 10.9 Partial index

```javascript
db.appointments.createIndex(
  { appointment_date: 1 },
  { partialFilterExpression: { status: "Pending" } }
)
```

A partial index contains only documents matching its filter. Queries should include a compatible predicate to use it.

## 10.10 `explain("executionStats")`

```javascript
db.patients.find({ patient_id: "P101" }).explain("executionStats")
```

Look for:

| Plan/stat | Meaning |
|---|---|
| `COLLSCAN` | Collection scan: examines collection documents |
| `IXSCAN` | Index scan: scans index entries |
| `nReturned` | Number of documents returned |
| `totalDocsExamined` | Documents examined |
| `totalKeysExamined` | Index keys examined |
| `executionTimeMillis` | Execution time reported for the operation |

Do not claim an index is better merely because it exists. Run `explain()` on the query, inspect the winning plan and examined counts, and compare before/after on the same data and environment.

## 10.11 Compare before and after adding an index

```javascript
// Before index
db.patients.find({ city: "Delhi" }).explain("executionStats")

// Create index
db.patients.createIndex({ city: 1 })

// After index
db.patients.find({ city: "Delhi" }).explain("executionStats")
```

A tiny sample dataset may still choose `COLLSCAN`; that does not prove the index is broken. The query planner considers collection size and estimated cost.

## 10.12 Covered query

A covered query is satisfied entirely from an index without fetching the full documents.

```javascript
// Create compound index
db.patients.createIndex({ patient_id: 1, name: 1 })

// Query only the fields contained in the index; exclude _id
db.patients.find(
  { patient_id: "P101" },
  { _id: 0, patient_id: 1, name: 1 }
).explain("executionStats")
```

For a covered query, the explain plan should indicate an index-only result (often visible through absence of a FETCH stage, depending on plan format). The query must not require a field that is missing from the index; `_id` must be excluded unless it is part of the index.

## 10.13 Force an index with `hint()` (demonstration only)

```javascript
db.patients.find({ city: "Delhi" }).hint({ city: 1 })
```

Do not use `hint()` as a substitute for understanding the query planner. In normal workloads, allow the planner to choose unless you have measured evidence.

## 10.14 Index statistics

```javascript
db.patients.aggregate([{ $indexStats: {} }])
```

---

# 11. Text search, advanced querying, and validation

## 11.1 Text search workflow

```javascript
// First create a text index
db.medical_records.createIndex({ diagnosis: "text", notes: "text" })

// Then search
db.medical_records.find({ $text: { $search: "cardiac review" } })
```

Text search differs from regex: a text index is designed for tokenized text search, while regex matches a pattern in a string.

## 11.2 Schema validation — why and how

MongoDB is flexible, but flexibility does not mean you should accept invalid documents. JSON Schema validation can enforce required fields, BSON types, and value ranges.

```javascript
db.createCollection("validatedPatients", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["patient_id", "name", "age"],
      properties: {
        patient_id: {
          bsonType: "string",
          description: "must be a string and is required"
        },
        name: {
          bsonType: "string"
        },
        age: {
          bsonType: "int",
          minimum: 0,
          maximum: 120
        },
        city: {
          bsonType: "string"
        },
        medical_history: {
          bsonType: "array",
          items: { bsonType: "string" }
        }
      }
    }
  },
  validationLevel: "strict",
  validationAction: "error"
})
```

Test valid data:

```javascript
db.validatedPatients.insertOne({
  patient_id: "P201",
  name: "Sample Patient",
  age: 35,
  city: "Delhi",
  medical_history: ["Diabetes"]
})
```

Test invalid data (should be rejected):

```javascript
db.validatedPatients.insertOne({
  patient_id: "P202",
  name: "Invalid Patient",
  age: "thirty"
})
```

The `age` field is a string, but the validator requires an integer.

## 11.3 Add a validator to an existing collection

```javascript
db.runCommand({
  collMod: "patients",
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["patient_id", "name"],
      properties: {
        patient_id: { bsonType: "string" },
        name: { bsonType: "string" },
        age: { bsonType: ["int", "long", "double", "decimal"] }
      }
    }
  },
  validationLevel: "strict",
  validationAction: "error"
})
```

Existing documents are not all retroactively rejected merely because the validator is added; validation is applied to inserts/updates according to the configured level. Test with a new document.

---

# 12. Transactions — atomic multi-document operations

## 12.1 What is a transaction?

A transaction groups multiple database operations so they commit together or are aborted together. This is useful when a business operation changes multiple documents/collections and partial success would be incorrect — e.g., booking an appointment and creating its invoice.

**Requirement:** multi-document transactions require a replica set or a sharded cluster. A simple standalone `mongod` does not support them.

## 12.2 Transaction template in `mongosh`

The following example requires a replica set. Select `HospitalDB` first if you want to run it.

```javascript
const session = db.getMongo().startSession();
const sessionDB = session.getDatabase("HospitalDB");

try {
  session.startTransaction();

  sessionDB.appointments.insertOne({
    appointment_id: "A201",
    patient_id: "P101",
    doctor_id: "D101",
    appointment_date: new Date(),
    status: "Confirmed",
    consultation_fee: 800
  });

  sessionDB.billing.insertOne({
    invoice_id: "B201",
    patient_id: "P101",
    appointment_id: "A201",
    department: "Cardiology",
    amount: 800,
    payment_status: "Paid",
    payment_date: new Date()
  });

  session.commitTransaction();
  print("Transaction committed successfully");
} catch (error) {
  session.abortTransaction();
  print("Transaction aborted: " + error);
} finally {
  session.endSession();
}
```

In an interactive shell, if `const` variable names are already declared, use a new variable name or restart the shell before rerunning the complete block. The sample IDs must be unique in the relevant collections if you create unique indexes on them.

## 12.3 Transaction viva points

- **Atomicity:** all operations in the transaction commit or none do.
- **Consistency:** application/database invariants should hold before and after the transaction.
- **Isolation:** transaction operations are isolated according to MongoDB's transaction semantics/read concern.
- **Durability:** committed changes are persisted according to write concern and storage configuration.
- A single-document write is already atomic at the document level; a transaction is needed when the operation spans documents and requires all-or-nothing behavior.

---

# 13. Replica sets — primary and secondary

## 13.1 What is replication?

A replica set is a group of MongoDB `mongod` instances that maintain the same dataset. One member is primary and accepts writes; secondary members replicate the primary's operations. If the primary becomes unavailable, an eligible secondary can be elected primary.

## 13.2 Single-node replica set for local practice

A one-member replica set is useful for learning replica-set-only features such as transactions and change streams, but it does **not** provide high availability or a real secondary copy.

### Step A — stop Windows MongoDB service

```powershell
net stop MongoDB
```

### Step B — edit `mongod.cfg`

Add or merge this section:

```yaml
replication:
  replSetName: rs0
```

Do not accidentally duplicate an existing `replication:` key. Keep all existing storage/logging/network configuration. For a local-only practice setup, bind only to localhost.

### Step C — start service

```powershell
net start MongoDB
```

### Step D — initiate from `mongosh`

```javascript
rs.initiate({
  _id: "rs0",
  members: [
    { _id: 0, host: "localhost:27017" }
  ]
})
```

Wait a few seconds, then run:

```javascript
rs.status()
rs.conf()
db.adminCommand({ hello: 1 }) // reports whether this member is primary/secondary
```

Look for the member state `PRIMARY` in `rs.status()`.

## 13.3 Three local members for primary/secondary demonstration (advanced practice)

This is more complex. Use it only on your own computer with permission and enough resources. You need three separate data folders and three running `mongod` processes. Open **three separate PowerShell windows**.

Create folders once:

```powershell
New-Item -ItemType Directory -Force C:\data\rs0, C:\data\rs1, C:\data\rs2
```

Stop the Windows `MongoDB` service first if it is already using port `27017`:

```powershell
net stop MongoDB
```

Start one process in each separate PowerShell window (use your actual MongoDB executable path if `mongod` is not in PATH):

```powershell
mongod --replSet rsLab --port 27017 --dbpath C:\data\rs0 --bind_ip localhost
```

```powershell
mongod --replSet rsLab --port 27018 --dbpath C:\data\rs1 --bind_ip localhost
```

```powershell
mongod --replSet rsLab --port 27019 --dbpath C:\data\rs2 --bind_ip localhost
```

Connect to the first member using a fourth terminal:

```powershell
mongosh "mongodb://localhost:27017"
```

Initiate the set:

```javascript
rs.initiate({
  _id: "rsLab",
  members: [
    { _id: 0, host: "localhost:27017" },
    { _id: 1, host: "localhost:27018" },
    { _id: 2, host: "localhost:27019" }
  ]
})
```

Check:

```javascript
rs.status()
rs.conf()
```

A three-member set generally elects one primary and keeps two secondaries when all are healthy. A production replica set should normally use separate machines/hosts and appropriate authentication, keyfiles/TLS, backups, and network controls. This local setup is only a lab demonstration.

## 13.4 Read/write checks

Connect to the replica set:

```powershell
mongosh "mongodb://localhost:27017,localhost:27018,localhost:27019/?replicaSet=rsLab"
```

Then:

```javascript
use ReplicationDemo
db.items.insertOne({ name: "sample", createdAt: new Date() })
db.items.find()
rs.status()
```

## 13.5 Useful replica-set commands

```javascript
rs.status()                  // member states and health
rs.conf()                    // replica-set configuration
rs.stepDown(60)              // make the current primary step down (can disrupt work)
rs.printReplicationInfo()    // oplog information
rs.printSecondaryReplicationInfo() // secondary lag information
```

Do not run `rs.stepDown()` unless the question specifically asks for failover demonstration and you understand the effect.

---

# 14. Change streams — monitor live changes

## 14.1 What is a change stream?

A change stream lets an application or shell watch inserts, updates, deletes, and other supported change events as they occur. It requires a replica set or sharded cluster.

## 14.2 Watch all appointment changes

Open a shell connected to a replica set:

```javascript
use HospitalDB
const stream = db.appointments.watch()
while (stream.hasNext()) {
  printjson(stream.next())
}
```

This loop waits for events. Keep it running in one shell and insert a document from a second shell:

```javascript
use HospitalDB
db.appointments.insertOne({
  appointment_id: "A301",
  patient_id: "P101",
  doctor_id: "D101",
  appointment_date: new Date(),
  status: "Pending",
  consultation_fee: 800
})
```

The first shell should display an event.

## 14.3 Watch only inserts

```javascript
const insertStream = db.appointments.watch([
  { $match: { operationType: "insert" } }
])
while (insertStream.hasNext()) {
  printjson(insertStream.next())
}
```

## 14.4 Watch inserts and updates; request updated full document

```javascript
const changes = db.appointments.watch(
  [
    { $match: { operationType: { $in: ["insert", "update"] } } }
  ],
  { fullDocument: "updateLookup" }
)
while (changes.hasNext()) {
  printjson(changes.next())
}
```

To stop the stream loop, interrupt the running shell operation (usually `Ctrl + C`).

---

# 15. Sharding — concepts and command templates

## 15.1 What is sharding?

Sharding horizontally partitions a collection's data across multiple shards. Each shard is typically a replica set. A `mongos` router receives client operations and routes them to the appropriate shards. Config servers store cluster metadata.

| Component | Role |
|---|---|
| Shard | Stores a subset of the sharded data |
| `mongos` | Query router used by clients |
| Config server replica set | Stores sharded-cluster metadata |
| Shard key | Field(s) used to distribute documents |
| Chunk | Range/range-like partition of the shard-key space |

## 15.2 Shard key choice

A good shard key should support even distribution and common query patterns. Avoid a monotonically increasing key that sends all new writes to one chunk unless the deployment design handles that pattern. A poor shard key can create hotspots or scatter-gather queries.

## 15.3 Commands run against a properly configured sharded cluster

**These are not commands that turn a standalone server into a cluster.** A sharded cluster must first be deployed with config servers, shard replica sets, and `mongos`.

Connect to `mongos`, not directly to one shard:

```powershell
mongosh "mongodb://localhost:27017"
```

Example cluster shell commands (the actual router port/topology depends on how the cluster was configured):

```javascript
// Display cluster status
sh.status()

// Add a shard replica set (example address only)
sh.addShard("shard1/localhost:27018,localhost:27019,localhost:27020")

// Enable a database for sharding (needed in older workflows; may be redundant in newer versions)
sh.enableSharding("HospitalDB")

// Shard a collection by a hashed patient identifier
sh.shardCollection("HospitalDB.appointments", { patient_id: "hashed" })

// Detailed sharding status
db.printShardingStatus()
```

The `sh.addShard()` values above are illustrative. They must match actual running replica-set members. Never copy them as if those servers already exist.

## 15.4 What to write if you cannot create a cluster during exam

> Sharding cannot be demonstrated on a standalone MongoDB instance. A sharded deployment requires a `mongos` router, config server replica set, and one or more shard replica sets. After provisioning those components, the database/collection can be sharded using a suitable shard key with `sh.shardCollection()`. The shard key should be chosen to distribute writes and support the application's query patterns.

---

# 16. Query profiling, monitoring, and database administration

## 16.1 Database and collection information

```javascript
// Database statistics
db.stats()

// Collection statistics
db.patients.stats()

// List collection names
show collections

// List indexes on a collection
db.patients.getIndexes()

// List collection names through a helper
db.getCollectionNames()
```

## 16.2 Server status and current operations

```javascript
// Server status (large output)
db.serverStatus()

// Basic ping
db.adminCommand({ ping: 1 })

// Current operations (requires appropriate privileges for full visibility)
db.currentOp()

// Current connection count
db.serverStatus().connections
```

## 16.3 Database profiler

Profiler levels:

- `0`: off.
- `1`: log slow operations based on the threshold/filter.
- `2`: log all operations (heavy; use only for a short lab demonstration).

```javascript
// Set profiling to log operations slower than 100 ms
db.setProfilingLevel(1, { slowms: 100 })

// Inspect profiling level and settings
db.getProfilingStatus()

// Read profiler records (profile collection)
db.system.profile.find().sort({ ts: -1 }).limit(10)

// Turn profiler off
db.setProfilingLevel(0)
```

The profiler itself adds overhead. Do not leave level 2 enabled on a production system.

## 16.4 Slow query optimization workflow

1. Identify the slow query (application log/profiler/monitoring).
2. Run the same query with `explain("executionStats")`.
3. Check `COLLSCAN`, `IXSCAN`, `totalDocsExamined`, `totalKeysExamined`, and `nReturned`.
4. Create a candidate index that matches the filter/sort pattern.
5. Run `explain()` again and compare.
6. Check whether the index is used and whether examined counts/time improve.
7. Avoid adding many unnecessary indexes because writes and storage become more expensive.

Example:

```javascript
db.appointments.find({ doctor_id: "D101", status: "Completed" })
  .explain("executionStats")

db.appointments.createIndex({ doctor_id: 1, status: 1 })

db.appointments.find({ doctor_id: "D101", status: "Completed" })
  .explain("executionStats")
```

---

# 17. Backup, restore, import, and export

These are generally **Windows terminal commands**, not `mongosh` commands. They require MongoDB Database Tools to be installed and available in `PATH`.

## 17.1 Backup one database with `mongodump`

PowerShell:

```powershell
mongodump --db HospitalDB --out C:\MongoBackups
```

This creates a dump directory under `C:\MongoBackups`.

With authentication (the command prompts for password when specified without a value):

```powershell
mongodump --host 127.0.0.1 --port 27017 --username examAdmin --authenticationDatabase admin --password --db HospitalDB --out C:\MongoBackups
```

## 17.2 Restore with `mongorestore`

```powershell
mongorestore --db HospitalDB C:\MongoBackups\HospitalDB
```

For a full dump restore, the path may be the dump root rather than an individual database folder. Check the folder structure created by your `mongodump` command.

## 17.3 Export collection to JSON

```powershell
mongoexport --db HospitalDB --collection patients --out patients.json --jsonArray
```

## 17.4 Export collection to CSV

```powershell
mongoexport --db HospitalDB --collection patients --type=csv --fields=patient_id,name,age,city --out patients.csv
```

## 17.5 Import JSON file

```powershell
mongoimport --db HospitalDB --collection patients --file patients.json --jsonArray
```

## 17.6 Important backup difference

- `mongodump` / `mongorestore`: BSON-oriented logical backup/restore tools.
- `mongoexport` / `mongoimport`: JSON/CSV data interchange tools.
- A backup should be tested by restoring it. A successful dump alone does not prove your recovery procedure works.

---

# 18. Mini-project quick templates

The same command structures work for all mini-projects. Change collection names/fields to match the prompt.

## 18.1 E-commerce Product Catalog Management

Collections: `products`, `categories`, optionally `reviews` and `inventory`.

```javascript
use EcommerceDB

db.products.insertMany([
  { product_id: "PR101", name: "Laptop", category: "Electronics", brand: "BrandA", price: 55000, stock: 8, tags: ["computer", "portable"], rating: 4.5 },
  { product_id: "PR102", name: "Mouse", category: "Accessories", brand: "BrandB", price: 700, stock: 25, tags: ["wireless"], rating: 4.2 },
  { product_id: "PR103", name: "Keyboard", category: "Accessories", brand: "BrandC", price: 1500, stock: 12, tags: ["mechanical"], rating: 4.6 }
])

// Filter products below a price
db.products.find({ price: { $lt: 2000 } })

// In stock
db.products.find({ stock: { $gt: 0 } })

// Category filter and price sort
db.products.find({ category: "Accessories" }).sort({ price: 1 })

// Reduce stock after sale
db.products.updateOne({ product_id: "PR101" }, { $inc: { stock: -1 } })

// Revenue/value of inventory by category
db.products.aggregate([
  { $group: {
      _id: "$category",
      products: { $sum: 1 },
      inventoryValue: { $sum: { $multiply: ["$price", "$stock"] } }
  } },
  { $sort: { inventoryValue: -1 } }
])

// Indexes
db.products.createIndex({ product_id: 1 }, { unique: true })
db.products.createIndex({ category: 1, price: 1 })
db.products.createIndex({ name: "text", tags: "text" })

// Text search
db.products.find({ $text: { $search: "wireless keyboard" } })
```

## 18.2 Library Management Document Database

Collections: `books`, `members`, `loans`.

```javascript
use LibraryDB

db.books.insertMany([
  { book_id: "B101", title: "Database Systems", author: "Author A", category: "Computer Science", copies_total: 5, copies_available: 3 },
  { book_id: "B102", title: "Operating Systems", author: "Author B", category: "Computer Science", copies_total: 4, copies_available: 4 },
  { book_id: "B103", title: "Discrete Mathematics", author: "Author C", category: "Mathematics", copies_total: 6, copies_available: 2 }
])

db.members.insertMany([
  { member_id: "M101", name: "Aarav", email: "aarav@example.test", active: true },
  { member_id: "M102", name: "Diya", email: "diya@example.test", active: true }
])

db.loans.insertMany([
  { loan_id: "L101", book_id: "B101", member_id: "M101", issue_date: ISODate("2026-11-01T00:00:00Z"), due_date: ISODate("2026-11-15T00:00:00Z"), status: "Issued" },
  { loan_id: "L102", book_id: "B103", member_id: "M102", issue_date: ISODate("2026-11-04T00:00:00Z"), due_date: ISODate("2026-11-18T00:00:00Z"), status: "Returned" }
])

// Search books by category
db.books.find({ category: "Computer Science" })

// Books currently unavailable
db.books.find({ copies_available: 0 })

// Issue a book: decrease copies, create loan (use a transaction if both must succeed together)
db.books.updateOne({ book_id: "B101", copies_available: { $gt: 0 } }, { $inc: { copies_available: -1 } })

// Overdue loans (adjust the current date if needed)
db.loans.find({ status: "Issued", due_date: { $lt: new Date() } })

// Count loans per member
db.loans.aggregate([
  { $group: { _id: "$member_id", loanCount: { $sum: 1 } } },
  { $sort: { loanCount: -1 } }
])

// Indexes
db.books.createIndex({ book_id: 1 }, { unique: true })
db.loans.createIndex({ member_id: 1, due_date: 1 })
```

## 18.3 IoT Sensor Data Analytics System

Collections: `devices`, `sensor_readings`.

```javascript
use IoTDB

db.sensor_readings.insertMany([
  { device_id: "S101", sensor_type: "temperature", value: 28.5, unit: "C", recorded_at: ISODate("2026-11-27T08:00:00Z") },
  { device_id: "S101", sensor_type: "temperature", value: 30.2, unit: "C", recorded_at: ISODate("2026-11-27T09:00:00Z") },
  { device_id: "S102", sensor_type: "humidity", value: 65, unit: "%", recorded_at: ISODate("2026-11-27T09:00:00Z") },
  { device_id: "S101", sensor_type: "temperature", value: 32.1, unit: "C", recorded_at: ISODate("2026-11-27T10:00:00Z") }
])

// Average reading per sensor type
db.sensor_readings.aggregate([
  { $group: { _id: "$sensor_type", averageValue: { $avg: "$value" }, readingCount: { $sum: 1 } } }
])

// Maximum reading per device
db.sensor_readings.aggregate([
  { $group: { _id: "$device_id", maxValue: { $max: "$value" } } },
  { $sort: { maxValue: -1 } }
])

// High temperature alerts
db.sensor_readings.find({ sensor_type: "temperature", value: { $gt: 30 } })

// Time-range analysis
db.sensor_readings.aggregate([
  { $match: {
      sensor_type: "temperature",
      recorded_at: {
        $gte: ISODate("2026-11-27T00:00:00Z"),
        $lt: ISODate("2026-11-28T00:00:00Z")
      }
  } },
  { $group: { _id: "$device_id", averageTemperature: { $avg: "$value" }, maxTemperature: { $max: "$value" } } }
])

// Index for common device/time queries
db.sensor_readings.createIndex({ device_id: 1, recorded_at: -1 })
db.sensor_readings.createIndex({ sensor_type: 1, recorded_at: -1 })
```

For a high-volume IoT scenario, discuss time-series collections, bucketing, retention, appropriate shard key, and indexes that match device/time queries. Do not invent a requirement to use a time-series collection if the question only asks for an ordinary collection.

## 18.4 Social Media Analytics and User Activity System

Collections: `users`, `posts`, `activities`, optionally `comments`.

```javascript
use SocialMediaDB

db.users.insertMany([
  { user_id: "U101", username: "aarav", city: "Delhi", followers: 1200, joined_at: new Date() },
  { user_id: "U102", username: "diya", city: "Noida", followers: 950, joined_at: new Date() }
])

db.posts.insertMany([
  { post_id: "POST101", user_id: "U101", text: "Learning MongoDB aggregation", tags: ["mongodb", "database"], likes: 150, created_at: new Date() },
  { post_id: "POST102", user_id: "U102", text: "A new day", tags: ["life"], likes: 75, created_at: new Date() }
])

db.activities.insertMany([
  { activity_id: "ACT101", user_id: "U101", activity_type: "like", post_id: "POST102", created_at: new Date() },
  { activity_id: "ACT102", user_id: "U101", activity_type: "comment", post_id: "POST102", created_at: new Date() },
  { activity_id: "ACT103", user_id: "U102", activity_type: "like", post_id: "POST101", created_at: new Date() }
])

// Top posts by likes
db.posts.find().sort({ likes: -1 }).limit(5)

// Most active users
db.activities.aggregate([
  { $group: { _id: "$user_id", activityCount: { $sum: 1 } } },
  { $sort: { activityCount: -1 } },
  { $limit: 10 }
])

// Activity type counts
db.activities.aggregate([
  { $group: { _id: "$activity_type", total: { $sum: 1 } } },
  { $sort: { total: -1 } }
])

// Popular hashtags (flatten tags array)
db.posts.aggregate([
  { $unwind: "$tags" },
  { $group: { _id: "$tags", postCount: { $sum: 1 } } },
  { $sort: { postCount: -1 } }
])

// Indexes
db.posts.createIndex({ user_id: 1, created_at: -1 })
db.activities.createIndex({ user_id: 1, created_at: -1 })
db.posts.createIndex({ text: "text", tags: "text" })
```

---

# 19. Universal commands for all case-study topics

| If question says… | Use… |
|---|---|
| Create database | `use DatabaseName` then write data/create collection |
| Create collection | `db.createCollection("name")` |
| Insert one/many | `insertOne()`, `insertMany()` |
| Display all | `find()` |
| Search exact match | `find({ field: value })` |
| Greater/less than | `$gt`, `$gte`, `$lt`, `$lte` |
| One of values | `$in` |
| Exclude values | `$nin` |
| Both conditions | `$and` or combined fields |
| Either condition | `$or` |
| Pattern search | `$regex` |
| Array contains value | `{ arrayField: "value" }` |
| Array contains all | `$all` |
| Array length | `$size` |
| Nested field | `"parent.child"` |
| Select columns | projection argument to `find()` |
| Sort | `.sort({ field: 1/-1 })` |
| Top N | `.sort().limit(N)` |
| Update a field | `$set` |
| Increment numeric field | `$inc` |
| Add array member uniquely | `$addToSet` |
| Remove array member | `$pull` |
| Delete matching records | `deleteMany()` |
| Count | `countDocuments()` or aggregation `$count` |
| Group and sum | `$group` + `$sum` |
| Average | `$avg` |
| Highest/lowest | `$max` / `$min` |
| Flatten array | `$unwind` |
| Join collections | `$lookup` |
| Add index | `createIndex()` |
| Inspect index | `getIndexes()` |
| Query plan | `explain("executionStats")` |
| Full-text search | text `createIndex()` + `$text` |
| Enforce field types | `$jsonSchema` validator |
| All-or-nothing multi-document work | transaction on replica set/sharded cluster |
| Primary/secondary | replica set; `rs.status()` |
| Split data across shards | sharded cluster; `sh.shardCollection()` |
| Watch modifications | change stream `watch()` on replica set/sharded cluster |
| Backup | terminal command `mongodump` |
| Restore | terminal command `mongorestore` |

---

# 20. Common errors and how to recover

## 20.1 `'mongosh' is not recognized`

Cause: Shell not installed, or its path is missing from PATH.

Fix:
1. Install MongoDB Shell MSI.
2. Close and reopen the terminal.
3. Check `mongosh --version`.
4. If still failing, add the folder containing `mongosh.exe` to PATH or invoke `mongosh.exe` using its full path.

## 20.2 `'mongod' is not recognized`

Cause: MongoDB Server is not installed or its `bin` folder is not in PATH.

Fix: Verify the server install directory, then run the full path to `mongod.exe` or add its `bin` folder to PATH.

## 20.3 `MongoDB` service does not exist

Possible causes:
- MongoDB was installed without the service option.
- Service name differs in the lab.
- Server was installed as a ZIP/manual deployment.

Fix:
- Open `services.msc` and look for the actual service.
- Ask the lab administrator for the service name.
- If using a manual deployment, start `mongod` with an approved `dbpath` and configuration. Do not invent a data directory on a managed lab machine.

## 20.4 `net start MongoDB` — Access is denied

Run Command Prompt/PowerShell as Administrator, or ask the lab administrator. Do not try to bypass lab permissions.

## 20.5 `ECONNREFUSED 127.0.0.1:27017`

Cause: No server is listening at that address/port.

Fix:
1. Check `sc query MongoDB`.
2. Start service with `net start MongoDB` if authorized.
3. Confirm the configured port in `mongod.cfg`.
4. Use the host/port provided by the lab if the database is on another machine.

## 20.6 `Authentication failed`

Check all of these:
- Username spelling.
- Password spelling/case.
- `--authenticationDatabase` is the database where the user was created.
- The user has a role for the database/operation.
- You are connecting to the intended server/port.

Example: if `hospitalApp` was created in `HospitalDB`, authenticate against `HospitalDB`, not automatically `admin`.

## 20.7 `not authorized on ... to execute command`

The user lacks the required privilege. Connect with the approved admin user or request the correct role. Do not assume a `readWrite` user can create users or change server-level configuration.

## 20.8 `Namespace ... already exists` or collection already exists

The collection is already present. Run `show collections` and continue. Do not drop it just to remove the message.

## 20.9 `E11000 duplicate key error`

A unique index rejected a duplicate value. Check for an existing document with that key:

```javascript
db.patients.find({ patient_id: "P101" })
```

Use a new unique business ID or update the existing record. Do not remove the unique index unless the question requires it.

## 20.10 `$text` search does not work

Create a text index first:

```javascript
db.medical_records.createIndex({ diagnosis: "text", notes: "text" })
```

A collection supports one text index definition, which can cover multiple fields.

## 20.11 Transaction says not supported / IllegalOperation

You are probably connected to a standalone server. Transactions across multiple documents need a replica set or sharded cluster. Check:

```javascript
db.adminCommand({ hello: 1 })
```

If no replica-set name/primary is shown, ask whether the lab supports replica-set configuration. Do not claim that the transaction ran if it did not.

## 20.12 Change stream says it requires replica set

Change streams need a replica set or sharded cluster. A standalone local server is insufficient.

## 20.13 Replica set not initialized

Check server startup configuration for `replication.replSetName: rs0`, restart the server, then run `rs.initiate()` once on one member. Do not issue `rs.initiate()` repeatedly after the set is already initialized; use `rs.status()` to inspect.

## 20.14 YAML configuration error

Check:
- Indentation uses spaces.
- Tabs were not used.
- You did not duplicate `security:`, `replication:`, or `net:` sections.
- You edited the config file used by the running service.
- The service can read the config file.

Restore the previous config if the server stops starting; do not delete the database files.

## 20.15 `mongodump` not recognized

Database Tools are not installed or their `bin` directory is not in PATH. This is separate from installing `mongod` and `mongosh`.

---

# 20A. Save and run a MongoDB script file

If you have many commands (for example, the sample data seed), save them in a `.js` file before the exam. This prevents repeated copy/paste errors.

1. Open Notepad or VS Code.
2. Paste MongoDB shell commands into a file, for example `C:\MongoDBScripts\hospital_setup.js`.
3. Save as plain text with `.js` extension.
4. Connect with `mongosh`, then load the script using a forward-slash path:

```javascript
load("C:/MongoDBScripts/hospital_setup.js")
```

The script runs inside the current shell connection, using the current user's permissions. Put `use HospitalDB` at the top of the file if the script should select that database. Avoid putting real passwords in scripts.

You can also run a script directly from PowerShell (depending on the installed `mongosh` version):

```powershell
mongosh "mongodb://127.0.0.1:27017" --file C:\MongoDBScripts\hospital_setup.js
```

If the exam rules prohibit prebuilt scripts or external files, type the commands yourself and follow the rules.

---

# 21. What to do in the exam room — offline runbook

## Before the exam (prepare at home/lab)

- [ ] Install MongoDB Community Server.
- [ ] Install `mongosh` separately.
- [ ] Verify `mongod --version`.
- [ ] Verify `mongosh --version`.
- [ ] Start the MongoDB service and connect locally.
- [ ] Run the HospitalDB seed script once and practise all queries.
- [ ] Test `createIndex()` and `explain("executionStats")`.
- [ ] If instructor permits, practise a single-node replica set for transactions/change streams.
- [ ] Install Database Tools if backup/restore may be examined.
- [ ] Save this Markdown file and the previous case-study playbook offline.
- [ ] Do not rely on Atlas or a cloud database: it needs network access.

## During the exam — first five minutes

1. Open the approved terminal.
2. Start the MongoDB service if required and permitted:

```powershell
net start MongoDB
```

3. Connect:

```powershell
mongosh
```

4. Select database:

```javascript
use DatabaseNameFromQuestion
```

5. Create collections and start inserting the sample data.
6. Verify after each stage using `show collections`, `find()`, and `countDocuments()`.

## Suggested order of implementation

| Priority | What to implement | Why |
|---:|---|---|
| 1 | Database + collections + sample data | Everything else depends on it |
| 2 | CRUD operations | Core marks and proves the database works |
| 3 | Filters, operators, projection, sort, limit | Common direct tasks |
| 4 | Aggregation | Often a large share of case-study work |
| 5 | Indexes + explain | Performance task |
| 6 | `$lookup`, text search, validation | Advanced but local-shell friendly |
| 7 | Transactions, replica sets, change streams | Check infrastructure requirement first |
| 8 | Sharding | Explain architecture and use commands only if cluster exists |
| 9 | Backup/restore | Only if Database Tools are installed and time permits |

## How to answer when the case study is not Hospital Management

Use a mapping table:

| Hospital example | E-commerce equivalent | Library equivalent | IoT equivalent | Social media equivalent |
|---|---|---|---|---|
| patients | customers | members | devices | users |
| doctors | products/sellers | books/authors | sensors | users/creators |
| appointments | orders | loans | sensor_readings | activities/posts |
| medical_records | reviews | issue_history | alerts | comments/activity |
| billing | payments | fines | operational cost | ad/revenue events |

The operation stays the same. Change the names and fields to the new domain.

---

# 22. Quick revision — definitions for viva

**Database:** A container for collections.  
**Collection:** A group of BSON documents.  
**Document:** A record made of field/value pairs.  
**BSON:** Binary JSON-like document representation used by MongoDB, with additional data types.  
**CRUD:** Create, Read, Update, Delete.  
**Schema:** The intended structure and rules for documents. MongoDB can be flexible, and validation can enforce rules.  
**Embedding:** Store related data inside the parent document.  
**Referencing:** Store an identifier to another document/collection.  
**Cursor:** An object/iterator used to retrieve query results; it can be iterated, limited, sorted, or converted to an array.  
**Index:** A data structure that helps locate documents efficiently.  
**Compound index:** An index containing multiple fields.  
**Multikey index:** An index created on an array field.  
**Text index:** An index used for text search.  
**Aggregation pipeline:** A sequence of transformation stages.  
**`$match`:** Filters pipeline documents.  
**`$group`:** Groups documents and calculates aggregate values.  
**`$unwind`:** Outputs one document per array element.  
**`$lookup`:** Combines data from another collection.  
**Replication:** Maintaining multiple copies of the same dataset in replica-set members.  
**Primary:** Replica-set member that normally accepts writes.  
**Secondary:** Replica-set member that replicates the primary's data.  
**Sharding:** Distributing a collection's data across multiple shards.  
**Shard key:** Field(s) used to distribute documents among shards.  
**Transaction:** A multi-operation all-or-nothing unit of work.  
**Profiler:** Tool that records database operations for performance diagnosis.  
**Change stream:** A mechanism to watch supported database changes.  
**Backup:** A recoverable copy of database data.  
**Authorization:** Controls which actions an authenticated user may perform.  
**Authentication:** Verifies the identity of a user/client.

---

# 23. High-value viva questions and model answers

### Q1. What is MongoDB?
MongoDB is a document-oriented NoSQL database that stores BSON documents in collections.

### Q2. What is BSON?
BSON is a binary representation of JSON-like documents. It supports types such as Date, ObjectId, and Decimal128.

### Q3. Database vs collection vs document?
A database contains collections; a collection contains documents; a document contains fields and values.

### Q4. Does MongoDB require a fixed schema?
No rigid table schema is required, but applications should use a consistent schema. Validation can enforce required fields and types.

### Q5. What is `_id`?
The unique identifier of a document. MongoDB creates an ObjectId `_id` if one is not supplied.

### Q6. What is the difference between `insertOne` and `insertMany`?
`insertOne` inserts one document; `insertMany` inserts an array of documents.

### Q7. What is the difference between `updateOne` and `updateMany`?
The first updates one matching document; the second updates all matching documents.

### Q8. `$set` vs `$inc`?
`$set` assigns a value; `$inc` adds a numeric amount to the current value.

### Q9. `$push` vs `$addToSet`?
`$push` always appends; `$addToSet` appends only if the value is not already present.

### Q10. `$in` vs `$all`?
`$in` matches if at least one listed value matches; `$all` requires all listed array values to be present.

### Q11. What is projection?
Projection controls which fields are returned by a query.

### Q12. What does `1` and `-1` mean in sort?
`1` is ascending and `-1` is descending.

### Q13. What is a cursor?
A cursor is an iterable result handle for query results. It can be iterated and combined with operations such as `sort`, `skip`, and `limit`.

### Q14. Embedding vs referencing?
Embed small related data read together; reference large, independently queried, shared, or unbounded data.

### Q15. What is an index?
An index is a data structure that helps queries find documents without scanning the full collection, at the cost of storage and write overhead.

### Q16. What is a compound index?
An index over more than one field. Field order is important and prefix fields are useful for query planning.

### Q17. What is a multikey index?
An index created on an array field. MongoDB indexes array values.

### Q18. What is a text index?
An index that supports text search on string content using `$text` and `$search`.

### Q19. What is aggregation?
Aggregation transforms and combines documents through ordered pipeline stages to produce analytics or reshaped results.

### Q20. `$match` vs `find()`?
Both can filter. `find()` returns matching documents directly; `$match` is a stage inside an aggregation pipeline.

### Q21. What does `$group` do?
It groups documents by a key and uses accumulators such as `$sum`, `$avg`, `$min`, and `$max`.

### Q22. What does `$unwind` do?
It deconstructs an array so each element can be processed as a separate pipeline document.

### Q23. What does `$lookup` do?
It performs a left-outer-join-style operation to bring matching documents from another collection into an array field.

### Q24. What is `COLLSCAN`?
A query plan stage that scans documents in the collection.

### Q25. What is `IXSCAN`?
A query plan stage that scans an index.

### Q26. What is `explain("executionStats")`?
It shows the chosen query plan and execution statistics such as documents/keys examined and documents returned.

### Q27. What is a covered query?
A query whose filter and returned fields are available from an index so MongoDB can answer it without fetching collection documents.

### Q28. What is replication?
Maintaining copies of the same data across replica-set members for redundancy and availability.

### Q29. Primary vs secondary?
The primary accepts ordinary writes. Secondaries replicate the primary's operations and may be eligible for election.

### Q30. What is sharding?
Horizontal distribution of collection data across multiple shards to scale storage and workload.

### Q31. What is a shard key?
A field or compound key used to distribute documents across shards.

### Q32. What is a transaction?
A group of operations that commit together or are aborted together. Multi-document transactions require a replica set or sharded cluster.

### Q33. What is a change stream?
A cursor-like mechanism that lets clients observe supported insert/update/delete and other change events; it requires a replica set or sharded cluster.

### Q34. What is schema validation?
Rules that restrict document shape, required fields, types, or values on inserts/updates.

### Q35. What is authentication vs authorization?
Authentication verifies who the user is; authorization determines what the user is allowed to do.

### Q36. What is a backup?
A recoverable copy of data. `mongodump` and `mongorestore` are common logical backup/restore tools.

### Q37. Why not create indexes on every field?
Indexes use storage and increase write cost because inserts, updates, and deletes must maintain the indexes. Create indexes for measured query patterns.

### Q38. Why use `$lookup` if MongoDB is NoSQL?
Some use cases still need to combine referenced data. MongoDB supports `$lookup`, but schema design should also consider embedding when related data is read together.

### Q39. Is a single-node replica set highly available?
No. It enables replica-set features locally but does not provide a second copy or failover to another member.

### Q40. Is sharding the same as replication?
No. Sharding distributes different portions of data across shards; replication maintains copies of each shard's data for redundancy.

---

# 24. Shell command syntax traps — avoid losing marks

| Incorrect / common mistake | Correct approach |
|---|---|
| `db.patients.find(city = "Delhi")` | `db.patients.find({ city: "Delhi" })` |
| SQL `SELECT * FROM patients` | `db.patients.find()` |
| SQL `UPDATE ... SET` | `db.patients.updateOne(filter, { $set: update })` |
| SQL `DELETE FROM` | `db.patients.deleteMany(filter)` |
| `db.createDatabase("HospitalDB")` | `use HospitalDB`; database becomes visible after data/collection is created |
| `db.patient.insert(...)` | Use `insertOne()` or `insertMany()` |
| Use `$gt` outside an object | `{ age: { $gt: 40 } }` |
| Write field path without `$` in aggregation expression | Use `"$age"` inside aggregation expressions |
| Query a date string when field is BSON Date | Use `ISODate(...)` / `new Date(...)` |
| `$text` before text index | Create text index first |
| Multi-document transaction on standalone | Use replica set/sharded cluster |
| Treat `rs.initiate()` as a three-node deployment | It initializes a set; the actual members must be running and configured |
| Treat `sh.shardCollection()` as creating a cluster | It only configures a collection after the sharded cluster exists |
| Run `mongodump` inside `mongosh` | Run it in Windows terminal/PowerShell |
| Use `deleteMany({})` accidentally | This deletes all documents in that collection; verify filter first |

---

# 25. One-page last-minute command sheet

```javascript
// DATABASE / COLLECTION
show dbs
use HospitalDB
db
show collections
db.createCollection("patients")

// INSERT
 db.patients.insertOne({ patient_id: "P101", name: "Rahul", age: 35 })
 db.patients.insertMany([{ patient_id: "P102", name: "Neha", age: 42 }])

// READ
 db.patients.find()
 db.patients.findOne({ patient_id: "P101" })
 db.patients.find({ age: { $gt: 40 } })
 db.patients.find({ city: "Delhi" }, { _id: 0, name: 1, city: 1 })
 db.patients.find().sort({ age: -1 }).limit(5)
 db.patients.countDocuments({})
 db.patients.distinct("city")

// UPDATE
 db.patients.updateOne({ patient_id: "P101" }, { $set: { contact: "9999999999" } })
 db.patients.updateMany({ city: "Delhi" }, { $set: { city_group: "NCR" } })
 db.patients.updateOne({ patient_id: "P101" }, { $inc: { age: 1 } })
 db.patients.updateOne({ patient_id: "P101" }, { $addToSet: { medical_history: "Asthma" } })

// DELETE
 db.patients.deleteOne({ patient_id: "P102" })
 db.appointments.deleteMany({ status: "Cancelled" })

// OPERATORS
 db.patients.find({ age: { $gte: 18, $lte: 60 } })
 db.patients.find({ city: { $in: ["Delhi", "Noida"] } })
 db.patients.find({ $or: [{ city: "Delhi" }, { age: { $gt: 50 } }] })
 db.patients.find({ medical_history: { $all: ["Diabetes", "Hypertension"] } })
 db.patients.find({ name: { $regex: "^R", $options: "i" } })
 db.patients.find({ "address.city": "Delhi" })

// AGGREGATION
 db.patients.aggregate([{ $group: { _id: "$city", total: { $sum: 1 } } }])
 db.appointments.aggregate([{ $match: { status: "Completed" } }, { $group: { _id: "$doctor_id", total: { $sum: 1 } } }, { $sort: { total: -1 } }])
 db.patients.aggregate([{ $unwind: "$medical_history" }, { $group: { _id: "$medical_history", total: { $sum: 1 } } }])

// INDEX / PERFORMANCE
 db.patients.createIndex({ patient_id: 1 })
 db.appointments.createIndex({ doctor_id: 1, appointment_date: 1 })
 db.patients.getIndexes()
 db.patients.find({ patient_id: "P101" }).explain("executionStats")

// TEXT SEARCH
 db.medical_records.createIndex({ diagnosis: "text", notes: "text" })
 db.medical_records.find({ $text: { $search: "blood sugar" } })

// VALIDATION / ADMIN
 db.getUsers()
 db.stats()
 db.serverStatus()
 db.setProfilingLevel(1, { slowms: 100 })
 db.setProfilingLevel(0)

// REPLICA SET / CHANGE STREAM (replica set required)
 rs.status()
 rs.conf()
 db.appointments.watch()

// EXIT
 exit
```

Windows terminal commands (not `mongosh`):

```powershell
mongod --version
mongosh --version
net start MongoDB
net stop MongoDB
sc query MongoDB
mongodump --db HospitalDB --out C:\MongoBackups
mongorestore --db HospitalDB C:\MongoBackups\HospitalDB
```

---

# 26. Offline references to keep with this file

The instructions above are intended to be self-contained. These official pages are included for preparation while you still have internet; do not expect them to load during the examination.

1. MongoDB Community Server on Windows: <https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-windows/>
2. Run MongoDB as a Windows service: <https://www.mongodb.com/docs/manual/administration/run-mongodb-windows/>
3. Install `mongosh`: <https://www.mongodb.com/docs/mongodb-shell/install/>
4. Connect to a deployment: <https://www.mongodb.com/docs/mongodb-shell/connect/>
5. Create/manage users: <https://www.mongodb.com/docs/manual/reference/method/db.createUser/>
6. Localhost exception: <https://www.mongodb.com/docs/manual/core/localhost-exception/>
6. Aggregation pipeline: <https://www.mongodb.com/docs/manual/core/aggregation-pipeline/>
7. Compound indexes: <https://www.mongodb.com/docs/manual/core/indexes/index-types/index-compound/>
8. Schema validation: <https://www.mongodb.com/docs/manual/core/schema-validation/>
9. Transactions: <https://www.mongodb.com/docs/manual/core/transactions/>
10. Deploy a replica set: <https://www.mongodb.com/docs/manual/tutorial/deploy-replica-set/>
11. Change streams: <https://www.mongodb.com/docs/manual/changeStreams/>
12. Shard keys: <https://www.mongodb.com/docs/manual/core/sharding-shard-key/>
13. Database Tools installation: <https://www.mongodb.com/docs/database-tools/installation/>
14. Backup/restore tools: <https://www.mongodb.com/docs/manual/tutorial/backup-and-restore-tools/>

---

# 27. Optional Linux (Ubuntu) quick setup reference

The main walkthrough uses Windows because that is the primary desktop setup in this guide. If your lab uses Ubuntu/Linux, these are common service and shell checks. Package names and repository setup differ by MongoDB major version, so install the exact version approved by the lab before going offline.

```bash
# Check tools
mongod --version
mongosh --version

# Start / stop / status for systemd service
sudo systemctl start mongod
sudo systemctl stop mongod
sudo systemctl status mongod

# Enable service on boot (optional)
sudo systemctl enable mongod

# Connect locally
mongosh "mongodb://127.0.0.1:27017"
```

On Linux, the configuration file is commonly `/etc/mongod.conf`. A replica-set setting is normally added under the YAML `replication:` section:

```yaml
replication:
  replSetName: rs0
```

After editing configuration, restart the service (only if permitted):

```bash
sudo systemctl restart mongod
```

Then connect with `mongosh` and run `rs.initiate(...)` once. Do not copy Windows `net start`/`net stop` commands into Linux terminal.

---

# Final reminder

This file is a practical reference, not a substitute for testing. Before the examination, run the setup on the same operating system and, ideally, the same MongoDB major version used in the lab. Verify that the service starts, `mongosh` connects, your sample data loads, and at least one CRUD query, one aggregation, one index/explain demonstration, and (if supported) one replica-set feature actually run. During the exam, use only the credentials and privileges authorized for that computer.
