# Advanced Database (MongoDB) — Topic-Wise Viva Question Bank

**Coverage:** Unit 2 — MongoDB Fundamentals and Data Modeling; Unit 3 — Advanced MongoDB Operations and Performance  
**Case-study anchor:** *Hospital Management and Patient Healthcare Information System Using MongoDB* (the uploaded three-page case study)  
**Purpose:** Prepare for oral questions about definitions, design decisions, command syntax, implementation choices, performance, administration, and practical limitations.

> **How to use this bank:** First learn the bold opening sentence of each answer. Then understand the explanation and the example. In a viva, answer the question asked directly; do not recite an entire paragraph. Where a question says “show”, be ready to write the corresponding command in `mongosh`.

> **Scope note:** No viva bank can predict literally every question an examiner could invent. This bank is intentionally broad and covers the syllabus, all 33 tasks in the supplied HospitalDB case study, and likely follow-up questions. Answers describe MongoDB concepts generally; exact features and command availability can depend on server version, edition, deployment topology, and privileges.

---

# Part I — Unit 2: MongoDB Fundamentals and Data Modeling

## 1. NoSQL and MongoDB fundamentals

### Q1. What is MongoDB?
**Answer:** MongoDB is a document-oriented NoSQL database. It stores records as BSON documents inside collections. Documents can contain nested objects and arrays, which makes it suitable for data whose structure changes or contains naturally related information.

### Q2. What is a database?
**Answer:** A database is an organized container for storing and managing related data. In MongoDB, a database contains collections, and collections contain documents.

### Q3. What is a collection?
**Answer:** A collection is a group of MongoDB documents, broadly comparable to a table in a relational database. Documents in one collection can have different fields, although applications usually maintain a consistent logical structure.

### Q4. What is a document?
**Answer:** A document is the basic record stored by MongoDB. It is made of field–value pairs and is represented in a JSON-like form. Values can include strings, numbers, dates, arrays, nested documents, Boolean values, and other BSON types.

### Q5. What is NoSQL?
**Answer:** NoSQL refers to database systems that do not rely exclusively on the traditional relational table model. Many NoSQL databases support flexible data models and are designed for particular scalability, availability, or data-access requirements.

### Q6. Does NoSQL mean “no SQL” or “no structure”?
**Answer:** Neither interpretation is fully correct. NoSQL is commonly understood as “not only SQL.” NoSQL databases still have data models and design rules. MongoDB has a flexible schema, but good applications still define and validate their expected document structure.

### Q7. What are the main categories of NoSQL databases?
**Answer:** The common categories are key–value, document, wide-column, and graph databases. MongoDB is a document database. The categories differ in how they represent data and the access patterns they optimize.

### Q8. What is the difference between SQL and NoSQL databases?
**Answer:** Relational databases organize data into tables with predefined columns and commonly use joins and SQL. MongoDB organizes data into BSON documents and collections, supports nested data, and uses a document query language. The correct choice depends on relationships, consistency needs, query patterns, and operational requirements—not on a claim that one model is always faster.

### Q9. Is MongoDB schema-less?
**Answer:** MongoDB is schema-flexible, not necessarily schema-less. Different documents may have different fields, but a production application should define expected fields, data types, constraints, and validation rules.

### Q10. When is MongoDB a good choice?
**Answer:** It can be a good choice when the application stores nested or evolving records, needs flexible document structures, or benefits from retrieving related data together in one document. It is also useful when its indexing, aggregation, replication, or sharding capabilities fit the workload.

### Q11. When might a relational database be preferable?
**Answer:** A relational database may be preferable when the application has many complex relationships, strict relational constraints, extensive joins, or an established relational reporting workload. MongoDB can model relationships, but the design should not force every workload into a document model.

### Q12. Is MongoDB a replacement for every relational database?
**Answer:** No. Database selection should be based on workload and data requirements. MongoDB is one database option, not a universal replacement for relational systems.

### Q13. What is the difference between a database, collection, and document?
**Answer:** A database is the top-level logical container; a collection groups related records; a document is one individual record. For HospitalDB, `patients` is a collection in the `HospitalDB` database, and one patient object is a document in that collection.

### Q14. What is the default port of MongoDB?
**Answer:** The default TCP port for a typical `mongod` server is **27017**. An installation can be configured to use a different port.

### Q15. What are `mongod` and `mongosh`?
**Answer:** `mongod` is the MongoDB database server process. `mongosh` is the interactive MongoDB shell client used to connect to a server and execute commands. Starting the shell does not itself start the database server.

### Q16. What is MongoDB Atlas?
**Answer:** MongoDB Atlas is MongoDB's managed cloud database service. MongoDB Community Server is a self-managed deployment that the organization installs and operates. The core document concepts are similar, but administration and some capabilities differ.

### Q17. What is the difference between MongoDB Community Server and Atlas?
**Answer:** Community Server is software that the user or organization runs and administers. Atlas is a managed service where MongoDB handles much of the infrastructure and operational management. Features, costs, access controls, and configuration options depend on the service tier.

### Q18. What is a CRUD operation?
**Answer:** CRUD stands for Create, Read, Update, and Delete. These are the four fundamental operations used to insert, retrieve, modify, and remove data.

### Q19. What does “flexible schema” mean in a practical application?
**Answer:** It means documents in a collection are not forced by default to contain an identical set of fields. For example, one patient may have an insurance object while another does not. The application can evolve, but it should maintain predictable structures for fields that it queries or updates.

### Q20. What is a use case or access pattern, and why does it matter in MongoDB?
**Answer:** An access pattern describes how the application reads and writes data—for example, “retrieve all appointments for a patient sorted by date.” MongoDB schema and index design should be driven by frequent access patterns, not just by drawing entities first.

---

## 2. MongoDB architecture and environment

### Q21. Explain MongoDB's basic architecture.
**Answer:** An application or shell connects to a MongoDB server process (`mongod`). The server authenticates and authorizes the client, parses the operation, selects an execution plan, reads or writes data through the storage engine, and returns results. A deployment can be standalone, a replica set, or a sharded cluster.

### Q22. What is a MongoDB server instance?
**Answer:** It is a running `mongod` process that accepts client connections and manages databases, collections, indexes, and storage. Multiple server instances can run as members of a replica set or as components of a sharded deployment.

### Q23. What is the storage engine?
**Answer:** A storage engine is the component responsible for managing how data is stored, retrieved, and maintained on disk and in memory. WiredTiger is the standard storage engine for many modern MongoDB deployments. Storage-engine details can depend on the MongoDB version and configuration.

### Q24. What is WiredTiger?
**Answer:** WiredTiger is MongoDB's commonly used storage engine. It supports features such as document-level concurrency control, compression, and checkpointing. It is not the query language; it is part of the server's storage layer.

### Q25. What is the role of the query planner?
**Answer:** The query planner evaluates candidate execution plans for a query and chooses a plan to execute. It may choose an index scan or a collection scan depending on indexes, query shape, and estimated cost.

### Q26. What is an index in the query execution path?
**Answer:** An index is an auxiliary data structure that can help MongoDB locate matching documents or provide sort order without examining every document. The query planner decides whether an available index is useful for a particular query.

### Q27. What is the difference between standalone, replica-set, and sharded deployments?
**Answer:** A standalone deployment is one `mongod` server without replication. A replica set is a group of servers maintaining copies of the same data for redundancy and high availability. A sharded cluster distributes data across multiple shards to scale storage and workload horizontally.

### Q28. What happens when I type `use HospitalDB` in `mongosh`?
**Answer:** The shell switches its current database context to `HospitalDB`. The database is not necessarily created on disk at that instant; it becomes visible after data is written or a collection is created.

### Q29. How do you list databases and collections?
**Answer:** Use `show dbs` to list databases, `show collections` to list collections in the current database, and `db.getCollectionNames()` to return collection names programmatically.

### Q30. How do you check the current database?
**Answer:** Run `db` in `mongosh`. It displays the database currently selected by the shell.

### Q31. How do you create a collection explicitly?
**Answer:** Use `db.createCollection("patients")`. A collection can also be created implicitly when a write operation first targets a collection that does not exist.

### Q32. What is the difference between `drop()` and `deleteMany({})`?
**Answer:** `db.collection.drop()` removes the collection itself, including its indexes. `db.collection.deleteMany({})` removes all documents but leaves the collection and its indexes. Both are destructive, so verify the target before running them.

### Q33. How do you check the MongoDB server version?
**Answer:** In `mongosh`, run `db.version()`. You can also use `db.adminCommand({ buildInfo: 1 })` for build information, subject to permissions.

### Q34. What should you check when `mongosh` says it cannot connect?
**Answer:** Check that `mongod` is running, the hostname and port are correct, the configured bind address allows the connection, the firewall is not blocking it, and authentication credentials are correct. A common local connection target is `mongodb://127.0.0.1:27017`.

### Q35. Is MongoDB installed merely because `mongosh` opens?
**Answer:** No. `mongosh` is a client. A running MongoDB server must be installed and available separately, locally or remotely.

### Q36. What is the purpose of the MongoDB configuration file?
**Answer:** It stores server settings such as the storage path, network port, bind IP, logging, security, and replica-set configuration. On Windows, the service commonly uses a `mongod.cfg` configuration file, but the location depends on the installation.

### Q37. What is `dbPath`?
**Answer:** `dbPath` is the directory where MongoDB stores its database files. The server process needs suitable permissions to read and write that directory.

### Q38. What is `bindIp`?
**Answer:** `bindIp` controls which network interfaces the server listens on. Binding only to localhost restricts access to the local machine. Exposing a server to a network requires careful firewall, authentication, and network-security configuration.

---

## 3. BSON and document structure

### Q39. What is BSON?
**Answer:** BSON stands for Binary JSON. It is MongoDB's binary-encoded document representation. It resembles JSON conceptually but supports additional types such as dates, ObjectIds, binary data, and several numeric types.

### Q40. Why does MongoDB use BSON instead of plain JSON?
**Answer:** BSON supports richer data types and a representation designed for efficient storage and traversal by the database. JSON is commonly used for interchange and display, while MongoDB stores documents as BSON.

### Q41. What is the difference between JSON and BSON?
**Answer:** JSON is a text-based data-interchange format with a smaller set of types. BSON is a binary serialization format with additional types, including dates and ObjectIds. A JSON date is typically represented as text, while BSON has a native date type.

### Q42. Name common BSON data types.
**Answer:** Common types include string, double, 32-bit integer, 64-bit integer, decimal, Boolean, date, ObjectId, array, embedded document, null, binary data, and timestamp. The exact BSON type list is broader.

### Q43. What is an embedded document?
**Answer:** It is a document nested inside another document. Example: a patient document can contain an `address` object with `city`, `state`, and `postal_code` fields.

### Q44. What is an array in MongoDB?
**Answer:** An array is an ordered list stored as a field value. It can contain scalar values, embedded documents, or a mixture of values. For example, `medical_history: ["Diabetes", "Hypertension"]`.

### Q45. What is `_id`?
**Answer:** `_id` is the primary identifier field for a document within a collection. MongoDB creates an `_id` value automatically if the inserted document does not supply one. The `_id` index is created automatically and enforces uniqueness within that collection.

### Q46. What is an ObjectId?
**Answer:** ObjectId is a 12-byte BSON type commonly used as the default `_id` value. It includes a timestamp component and other bytes that help make generated identifiers unique. It should be treated as an identifier, not as a guaranteed business sequence number.

### Q47. Can we use our own ID instead of ObjectId?
**Answer:** Yes. A collection can use a business identifier such as `patient_id: "P101"` as a separate field, or even supply a custom `_id`. The chosen `_id` must be unique within the collection.

### Q48. Why might we keep both `_id` and `patient_id`?
**Answer:** `_id` is MongoDB's document identity, while `patient_id` can be a readable business identifier used by users or external systems. Keeping both can be useful, but `patient_id` should have a unique index if duplicates are not allowed.

### Q49. Why should a date be stored as a BSON Date rather than a string?
**Answer:** A BSON Date represents a point in time and supports correct date comparisons, sorting, and date operators. A string may sort lexicographically and can contain inconsistent formats, making date calculations less reliable.

### Q50. What is the difference between `null` and a missing field?
**Answer:** A field with value `null` exists but has no value. A missing field is not present in the document. Queries such as `$exists` can distinguish these cases, while `{field: null}` can match both null and missing fields unless additional conditions are used.

### Q51. What is dot notation?
**Answer:** Dot notation accesses a nested field. For example, `{ "address.city": "Delhi" }` finds documents where the nested `city` field under `address` equals Delhi.

### Q52. Does field order matter in a MongoDB document?
**Answer:** In most application queries, field order is not used as a business rule. However, embedded-document equality comparisons can be sensitive to exact document structure and field order. Query nested fields individually when you need flexible matching.

---

## 4. CRUD operations

### Q53. How do you insert one document?
**Answer:** Use `insertOne()`. Example: `db.patients.insertOne({ patient_id: "P101", name: "Rahul Sharma", age: 35 })`. The result reports whether the insertion succeeded and the inserted identifier.

### Q54. How do you insert multiple documents?
**Answer:** Use `insertMany()` with an array of documents. Example: `db.doctors.insertMany([{doctor_id:"D101",name:"Dr. Amit"},{doctor_id:"D102",name:"Dr. Neha"}])`.

### Q55. What is the difference between `insertOne()` and `insertMany()`?
**Answer:** `insertOne()` inserts one document. `insertMany()` accepts an array and inserts multiple documents in one call. By default, bulk insertion is ordered; an error can stop later inserts. The `ordered` option can change this behavior.

### Q56. How do you retrieve all documents in a collection?
**Answer:** Use `db.collection.find({})`. For example, `db.patients.find({})` returns a cursor for all patient documents.

### Q57. What is the difference between `find()` and `findOne()`?
**Answer:** `find()` returns a cursor that can contain zero or many matching documents. `findOne()` returns one matching document or `null`. Without a sort, do not assume `findOne()` returns the newest or oldest record.

### Q58. How do you update one document?
**Answer:** Use `updateOne(filter, update)`. Example: `db.patients.updateOne({patient_id:"P101"},{$set:{contact:"9999999999"}})`. The filter identifies the target; the update document specifies the change.

### Q59. How do you update multiple documents?
**Answer:** Use `updateMany(filter, update)`. Example: `db.appointments.updateMany({status:"Scheduled"},{$set:{status:"Confirmed"}})`. Check the filter carefully because every matching document can be modified.

### Q60. What does `$set` do?
**Answer:** `$set` sets a field to a specified value. It creates the field if it does not exist and replaces the current value if it does.

### Q61. What does `$unset` do?
**Answer:** `$unset` removes a field from a document. Example: `{$unset:{temporary_note:""}}` removes `temporary_note` from matching documents.

### Q62. What does `$inc` do?
**Answer:** `$inc` increases or decreases a numeric field by the specified amount. Example: `{$inc:{visit_count:1}}`. It is useful for counters and avoids a separate read-then-write calculation.

### Q63. What is the difference between `$push` and `$addToSet`?
**Answer:** `$push` appends a value to an array and allows duplicates. `$addToSet` adds a value only if an equal value is not already present. Use `$addToSet` when array uniqueness is required.

### Q64. What does `$pull` do?
**Answer:** `$pull` removes all array elements matching a condition. Example: `db.patients.updateOne({patient_id:"P101"},{$pull:{medical_history:"Diabetes"}})` removes the matching string from that patient's array.

### Q65. How do you delete one document?
**Answer:** Use `deleteOne(filter)`. Example: `db.appointments.deleteOne({appointment_id:"A101"})`. The operation removes one matching document.

### Q66. How do you delete multiple documents?
**Answer:** Use `deleteMany(filter)`. Example: `db.appointments.deleteMany({status:"Cancelled"})`. This is appropriate for the HospitalDB task that asks to remove cancelled appointments.

### Q67. What happens if the delete filter is `{}`?
**Answer:** `deleteMany({})` matches every document and deletes all documents in the collection. It is destructive; never run it casually during a practical exam.

### Q68. What is `replaceOne()`?
**Answer:** `replaceOne()` replaces the entire matching document with a new document, except for the immutable `_id` identity. It differs from `$set`, which updates only specified fields and preserves other fields.

### Q69. What is an upsert?
**Answer:** Upsert means “update or insert.” If an update operation matches a document, it updates it; if no document matches and `upsert: true` is provided, MongoDB inserts a new document based on the filter and update.

### Q70. What are `matchedCount` and `modifiedCount`?
**Answer:** They are fields in the result of an update operation. `matchedCount` reports how many documents matched the filter. `modifiedCount` reports how many were actually changed; it can be zero even if a document matched but already contained the target value.

### Q71. What does `deletedCount` mean?
**Answer:** It reports the number of documents deleted by the delete operation.

### Q72. What is `findOneAndUpdate()` used for?
**Answer:** It atomically finds and updates one document and can return either the pre-update or post-update version depending on options. It is useful when an application needs to claim or modify one record safely.

### Q73. What is `bulkWrite()`?
**Answer:** `bulkWrite()` sends several write operations—such as inserts, updates, replacements, and deletes—in one bulk request. It can reduce communication overhead for batch processing.

### Q74. What is the difference between a MongoDB update operator and a replacement document?
**Answer:** An update operator such as `$set` changes selected fields. A replacement document supplies the new document contents, so fields omitted from the replacement are removed. Confusing these can accidentally delete data.

### Q75. How do you prevent duplicate business IDs?
**Answer:** Create a unique index, for example `db.patients.createIndex({patient_id:1},{unique:true})`. Application-level checking alone is not sufficient under concurrent insert requests because two requests could pass the check simultaneously.

---

## 5. Query operators and advanced find queries

### Q76. What is a query filter?
**Answer:** A query filter is the condition document passed to methods such as `find()`, `updateOne()`, or `deleteMany()`. It determines which documents match an operation.

### Q77. What are comparison operators?
**Answer:** Comparison operators compare field values. Common operators include `$eq`, `$ne`, `$gt`, `$gte`, `$lt`, and `$lte`.

### Q78. How do you find patients older than 40?
**Answer:** Use `db.patients.find({age:{$gt:40}})`. `$gt` means greater than.

### Q79. How do you find doctors with experience from 5 to 15 years, inclusive?
**Answer:** Use `db.doctors.find({experience:{$gte:5,$lte:15}})`. Both conditions apply to the same field.

### Q80. What does `$in` do?
**Answer:** `$in` matches a field whose value equals any value in a supplied array. Example: `db.doctors.find({specialization:{$in:["Cardiology","Neurology"]}})`.

### Q81. What does `$nin` do?
**Answer:** `$nin` matches documents where the field value is not in the supplied array. It can also match documents where the field is missing, so account for missing values when that distinction matters.

### Q82. What is `$and`?
**Answer:** `$and` requires all listed conditions to be true. MongoDB also performs an implicit AND when multiple fields or compatible conditions appear in the same filter document.

### Q83. What is `$or`?
**Answer:** `$or` matches a document when at least one listed condition is true. Example: `{$or:[{city:"Delhi"},{city:"Noida"}]}`.

### Q84. What is `$nor`?
**Answer:** `$nor` matches documents that fail all the listed conditions. It is the logical NOR operation.

### Q85. What does `$not` do?
**Answer:** `$not` performs a logical NOT on an operator expression for a field. It is often used with a comparison or regular-expression expression. It has different semantics from `$ne` in some cases, especially with arrays and missing fields.

### Q86. What does `$exists` do?
**Answer:** `$exists` checks whether a field is present. Example: `{insurance:{$exists:true}}` matches documents that contain the `insurance` field, even if its value is null.

### Q87. What does `$type` do?
**Answer:** `$type` matches fields by BSON type. It is useful when verifying that a field is stored as a date, string, number, or another required type.

### Q88. What is a regular expression query?
**Answer:** A regular expression query searches strings using a pattern. Example: `{name:{$regex:"^Dr\\.", $options:"i"}}` matches names beginning with `Dr.` case-insensitively. Avoid overly broad patterns on large collections without suitable design.

### Q89. What does the `i` regex option mean?
**Answer:** It enables case-insensitive matching. Other regex options exist, but `i` is the most common in simple name or text-like searches.

### Q90. What is the difference between `$regex` and a text index?
**Answer:** `$regex` applies a pattern to string values. A text index supports token-based text search with language-aware behavior. They solve different search problems; a text index is not a general replacement for every regex.

### Q91. How do you find patients with Diabetes in an array field?
**Answer:** If `medical_history` is an array of strings, use `db.patients.find({medical_history:"Diabetes"})`. MongoDB matches an array when one of its elements equals the queried value.

### Q92. What does `$all` do?
**Answer:** `$all` matches arrays that contain every specified element, regardless of order. Example: `{medical_history:{$all:["Diabetes","Hypertension"]}}`.

### Q93. What does `$elemMatch` do?
**Answer:** `$elemMatch` requires at least one array element to satisfy all the conditions inside it. It is especially important for arrays of embedded documents where multiple conditions must apply to the same element.

### Q94. What does `$size` do?
**Answer:** `$size` matches arrays containing an exact number of elements. Example: `{medical_history:{$size:2}}` finds patients with exactly two conditions. `$size` does not directly support arbitrary ranges; use another approach for range-based array lengths.

### Q95. How would you query an array of embedded objects?
**Answer:** Use dot notation for a simple nested field query, or `$elemMatch` when multiple conditions must be true for the same object. Example: `{medicines:{$elemMatch:{name:"DrugA",quantity:{$gt:1}}}}`.

### Q96. What is the difference between `$elemMatch` and dot notation on an array of objects?
**Answer:** Separate dot-notation conditions can be satisfied by different array elements. `$elemMatch` ensures the conditions are satisfied by one same array element. This difference can change the correctness of the result.

### Q97. How do you query a date range?
**Answer:** Use `$gte` and `$lt` or `$lte` with BSON Date values. Example: `db.appointments.find({appointment_date:{$gte:ISODate("2026-11-01"),$lt:ISODate("2026-12-01")}})`. A half-open interval avoids ambiguity at the next boundary.

### Q98. Why is `$lt` often used for the end of a date range instead of `$lte`?
**Answer:** Using an exclusive end boundary—such as dates greater than or equal to the start and less than the next period—avoids missing times on the final day and handles precision consistently.

### Q99. What does `$expr` do?
**Answer:** `$expr` allows aggregation expressions to be used inside a query filter. It can compare fields with each other, such as matching documents where `paid_amount` is greater than `bill_amount`.

### Q100. What is `distinct()`?
**Answer:** `distinct()` returns unique values for a field, optionally restricted by a filter. Example: `db.doctors.distinct("specialization")` returns the different specializations present.

### Q101. What is the difference between `$eq` and direct equality syntax?
**Answer:** `{age:35}` is shorthand for `{age:{$eq:35}}`. Both express equality for this simple query.

### Q102. How do you find values that are not equal to a given value?
**Answer:** Use `$ne`, for example `{status:{$ne:"Cancelled"}}`. Remember that `$ne` can also match documents where the field does not exist.

### Q103. Can query operators be combined?
**Answer:** Yes. For example, a doctor query can combine specialization `$in`, experience `$gte`, and fee `$lte` in one filter. Conditions on different fields are normally ANDed unless `$or` or another logical operator is used.

### Q104. What is a query predicate?
**Answer:** It is the condition that determines whether a document qualifies for a query. In MongoDB, the filter document expresses the predicate.

---

## 6. Projection, sorting, limiting, and cursors

### Q105. What is projection?
**Answer:** Projection controls which fields are returned by a query. It reduces unnecessary data transfer and can help form a covered query when the matching index contains all required fields.

### Q106. How do you return only patient name and city?
**Answer:** Use `db.patients.find({}, {name:1, city:1, _id:0})`. Inclusion projection returns the chosen fields; `_id` is included by default unless explicitly excluded.

### Q107. Can inclusion and exclusion be mixed in projection?
**Answer:** Generally, a projection uses inclusion or exclusion, with `_id` as the common exception. Do not mix inclusion and exclusion of ordinary fields in the same projection.

### Q108. How do you sort patients by age in ascending order?
**Answer:** Use `db.patients.find().sort({age:1})`. A value of `1` means ascending; `-1` means descending.

### Q109. How do you find the five most experienced doctors?
**Answer:** Use `db.doctors.find().sort({experience:-1}).limit(5)`. Add a tie-breaker field such as `_id` if a deterministic order is required when experience values are equal.

### Q110. What does `skip()` do?
**Answer:** `skip(n)` skips the first `n` results. It is often used for offset-based pagination, but large skip values can become inefficient because the server still has to advance through skipped results.

### Q111. What does `limit()` do?
**Answer:** `limit(n)` restricts a cursor to at most `n` results. It is useful for top-N queries and pagination.

### Q112. What is a cursor?
**Answer:** A cursor is a pointer-like result handle used to retrieve query results. MongoDB returns query results through cursors, allowing results to be consumed in batches rather than requiring all documents to be returned at once.

### Q113. What does `toArray()` do?
**Answer:** It consumes a cursor and returns its results as an array in the shell. It is convenient for small results, but loading a huge result set into memory is usually a bad idea.

### Q114. What do `forEach()` and `hasNext()` do on a cursor?
**Answer:** `forEach()` processes each returned document with a callback. `hasNext()` checks whether another document is available, and `next()` retrieves the next document.

### Q115. What is cursor batching?
**Answer:** MongoDB sends cursor results in batches. The client requests more results as needed. Batching controls transfer behavior and helps avoid returning an unbounded result set in one response.

### Q116. What is keyset pagination?
**Answer:** Keyset pagination uses the last-seen sort key as the next page's filter instead of using a large `skip()`. With an index and a stable unique tie-breaker, it is often more scalable for deep pagination.

---

## 7. Schema design and data modeling

### Q117. What is data modeling in MongoDB?
**Answer:** Data modeling is deciding how application data should be organized into documents, arrays, collections, and references. A good model is based on how data is read, written, updated, and retained.

### Q118. What is embedding?
**Answer:** Embedding stores related data as nested fields or arrays inside one parent document. It is useful when related data is usually read together, has a manageable size, and benefits from single-document atomic updates.

### Q119. What is referencing?
**Answer:** Referencing stores related records separately and keeps an identifier in one document that points to another. It is useful for independently managed entities, many-to-many relationships, or related data that can grow without bound.

### Q120. Give an example of embedding in HospitalDB.
**Answer:** A patient document can embed a small address object and perhaps a few emergency-contact details. These details are normally retrieved with the patient and have a limited size.

### Q121. Give an example of referencing in HospitalDB.
**Answer:** An appointment can store `patient_id` and `doctor_id` to refer to patient and doctor documents. Appointments form a potentially large history, so embedding every appointment inside a patient document could cause unbounded document growth.

### Q122. What are the advantages of embedding?
**Answer:** Embedding can reduce the number of queries, make reads simpler, improve locality, and allow related fields to be updated atomically in one document. It can also duplicate data and create growth or update-anomaly concerns if used indiscriminately.

### Q123. What are the advantages of referencing?
**Answer:** Referencing avoids duplicating large shared entities, supports independent updates, and avoids unbounded arrays in parent documents. It may require extra queries or `$lookup` when related data must be combined.

### Q124. What is denormalization?
**Answer:** Denormalization intentionally duplicates or precomputes data to optimize common reads. For example, an appointment might store a snapshot of the consultation fee so historical billing does not change when a doctor's current fee changes.

### Q125. What is normalization?
**Answer:** Normalization organizes data to reduce duplication and update anomalies, usually by separating entities and linking them. MongoDB can use normalized designs through references, but its model also supports deliberate denormalization.

### Q126. What is an unbounded array, and why is it dangerous?
**Answer:** An unbounded array grows without a reliable limit, such as embedding every appointment ever booked in a patient document. It can make documents very large, increase update costs, and eventually hit MongoDB's maximum BSON document size. A separate appointments collection is usually better.

### Q127. What is the maximum BSON document size?
**Answer:** The maximum BSON document size in MongoDB is **16 MiB**. Large files or growing event histories should generally be stored outside one ordinary document, for example in a separate collection or a file/object-storage system.

### Q128. What is the subset pattern?
**Answer:** The subset pattern stores a frequently used subset of related data in the main document and keeps the full or historical data separately. It reduces the cost of common reads while avoiding an enormous embedded array.

### Q129. What is the bucket pattern?
**Answer:** The bucket pattern groups many time-series or event records into manageable documents, often by time period or another partitioning key. It can reduce document overhead and support time-oriented queries when designed carefully.

### Q130. What is the computed pattern?
**Answer:** The computed pattern stores a precomputed result—such as a total or count—when recalculating it on every read would be too expensive. The application must keep the computed value consistent as source data changes.

### Q131. What is the extended-reference pattern?
**Answer:** It copies a small subset of frequently accessed fields from a referenced document into another document. For example, an appointment might keep `doctor_id` and `doctor_name` for convenient display while retaining the doctor reference for the full profile.

### Q132. What is the polymorphic pattern?
**Answer:** The polymorphic pattern stores documents with related but not identical structures in one collection. A common base of fields is shared, while some document types carry additional fields. Application logic or a type field distinguishes variants.

### Q133. What is the outlier pattern?
**Answer:** The outlier pattern handles exceptional documents that grow much larger than typical documents by moving exceptional data to a separate structure or collection. It prevents a few unusually large records from dictating the design for every record.

### Q134. How do you decide between embedding and referencing?
**Answer:** Ask whether related data is read together, how often it changes, whether it grows without bound, whether it is shared among many parents, and whether atomicity across the data is required. Embed bounded data commonly read together; reference independently managed or unbounded data.

### Q135. Would you embed all medical records inside one patient document?
**Answer:** Not necessarily. A few small and frequently accessed summary details could be embedded, but a patient's diagnosis and treatment history can grow over years. A separate `medical_records` collection with a `patient_id` reference is generally more scalable.

### Q136. Why is an appointment normally a separate collection in HospitalDB?
**Answer:** Appointments connect patients and doctors, have their own date, status, and fee, and can grow over time. They are queried by patient, doctor, date, and status. A separate collection supports these access patterns and avoids unbounded arrays.

### Q137. Should a patient's current address be embedded or referenced?
**Answer:** If the address is a small value object used only with the patient, embedding is usually simpler. If addresses are shared entities with independent lifecycle or need centralized updates, referencing may be justified.

### Q138. What is a schema validation rule?
**Answer:** It is a database-level rule that checks inserted or updated documents against specified conditions, such as required fields, allowed BSON types, ranges, or enumerated values. MongoDB commonly uses JSON Schema-style validation.

### Q139. Why use validation if MongoDB has a flexible schema?
**Answer:** Flexibility does not mean accepting invalid data is desirable. Validation prevents inconsistent records—for example, a string where a date is expected or an invalid appointment status—while still allowing optional fields and controlled variation.

### Q140. Does schema validation guarantee every business rule?
**Answer:** No. It can enforce many structural and field-level constraints, but some cross-document rules and complex business workflows belong in application logic or transactions. Validation is one layer of data integrity, not the entire business logic system.

---

## 8. Indexing concepts and index types

### Q141. What is an index?
**Answer:** An index is a data structure that stores field values in an organized way with references to documents. It helps MongoDB find matching records or produce sorted results without scanning the entire collection.

### Q142. Why are indexes important?
**Answer:** Indexes can reduce the number of documents examined and improve filtering and sorting. They also consume disk and memory and add work to inserts, updates, and deletes, so indexes should be selected for real query patterns.

### Q143. Does MongoDB automatically create any index?
**Answer:** Yes. MongoDB automatically creates a unique index on `_id` for each collection. Other indexes generally need to be created explicitly.

### Q144. What is a single-field index?
**Answer:** It indexes one field, for example `db.patients.createIndex({patient_id:1})`. It supports queries and sorts that can use that field and suitable prefixes.

### Q145. What is a compound index?
**Answer:** It indexes multiple fields in a defined order. Example: `db.appointments.createIndex({doctor_id:1,appointment_date:1})`. Field order matters because the compound index supports its prefixes and certain sort patterns.

### Q146. What is the compound-index prefix rule?
**Answer:** A compound index can generally support queries on its leading field or a contiguous prefix of its fields. An index on `{doctor_id:1, appointment_date:1}` can support queries on `doctor_id`, and on both fields, but it is not equivalent to a dedicated index on `appointment_date` alone.

### Q147. What is a multikey index?
**Answer:** A multikey index is created when an indexed field contains an array. MongoDB indexes the array's elements, allowing queries that match elements within the array. It has design constraints, especially for compound indexes over multiple array fields.

### Q148. What is a unique index?
**Answer:** A unique index prevents duplicate indexed key values according to its uniqueness rules. It is useful for unique patient IDs, usernames, or email addresses.

### Q149. What is a text index?
**Answer:** A text index indexes string content for text search. It supports `$text` queries and is useful for searching textual descriptions or medical-record notes. It has language, tokenization, and index-design limitations.

### Q150. What is a TTL index?
**Answer:** A TTL (time-to-live) index allows MongoDB to automatically remove documents after a configured time interval based on a date field. It is useful for expiring temporary sessions or short-lived records, not for deleting important medical history without a retention policy.

### Q151. What is a geospatial index?
**Answer:** A geospatial index supports queries involving geographic coordinates and shapes. MongoDB provides index types such as `2dsphere` for spherical geometry. It could be used for location-aware services such as nearby clinics.

### Q152. What is a hashed index?
**Answer:** A hashed index stores hashed values of a field and can support equality-based access patterns. Hashed indexes are also commonly considered when choosing a shard key, but they are not useful for ordinary range ordering on the original field.

### Q153. What is a partial index?
**Answer:** A partial index only indexes documents that satisfy a specified filter expression. It can reduce index size and maintenance work when queries commonly target a subset, such as active appointments.

### Q154. What is a sparse index?
**Answer:** A sparse index skips documents that do not contain the indexed field. Partial indexes are more flexible for many use cases. Understand the distinction because uniqueness and missing-field behavior can affect results.

### Q155. What is a covered query?
**Answer:** A covered query is answered entirely from an index without fetching the full documents. The query's filter and returned projection fields must be available in the index, and the query plan must actually use it.

### Q156. Why can too many indexes be harmful?
**Answer:** Every index uses disk and memory and must be maintained during writes. Too many indexes can slow inserts, updates, and deletes, increase storage, and complicate planning. Create indexes for important query patterns, not for every field automatically.

### Q157. How do you list indexes?
**Answer:** Run `db.collection.getIndexes()`. It displays index definitions, including the automatic `_id` index.

### Q158. How do you remove an index?
**Answer:** Use `db.collection.dropIndex("index_name")` or a key pattern, after confirming the index is not needed by important queries or constraints.

### Q159. What is index selectivity?
**Answer:** Selectivity describes how well a predicate narrows the possible documents. A field with many distinct values often has higher selectivity than a field with only a few values, although the best index depends on the complete query and workload.

### Q160. What is index cardinality?
**Answer:** Cardinality is the number of distinct values in a field or index. High-cardinality fields have many different values; low-cardinality fields have few. It influences index usefulness but does not alone determine whether an index is worthwhile.

### Q161. How would you index HospitalDB appointments?
**Answer:** A compound index such as `{doctor_id:1, appointment_date:1}` can support a doctor's appointments within a date range. If the application also frequently queries by patient and date, a separate `{patient_id:1, appointment_date:1}` index may be justified.

### Q162. Why does compound index field order matter?
**Answer:** MongoDB uses the field order to organize index keys. It affects which query prefixes and sorts the index can support. Order should reflect equality filters, range filters, and sort requirements of the actual query patterns.

### Q163. Can an index make every query faster?
**Answer:** No. An index may not help if the query returns most of the collection, does not align with the index, or requires a sort or transformation the index cannot satisfy. Maintaining the index also slows writes.

### Q164. What is index intersection?
**Answer:** Index intersection is when the query planner can combine multiple indexes to satisfy a query. It is not always as efficient as a well-designed compound index, so inspect the actual execution plan.

### Q165. What is a collation-aware index?
**Answer:** An index can be created with a collation that defines string comparison rules, such as case-insensitive comparisons for a particular locale. The query must use a compatible collation to use that index for collation-sensitive comparisons.

---

# Part II — Unit 3: Advanced MongoDB Operations and Performance

## 9. Aggregation framework and pipeline stages

### Q166. What is the aggregation framework?
**Answer:** The aggregation framework processes documents through a sequence of stages called a pipeline. Each stage filters, transforms, groups, joins, sorts, or summarizes the documents to produce analytical results.

### Q167. What is an aggregation pipeline?
**Answer:** It is an ordered array of stages passed to `aggregate()`. Each stage receives documents from the previous stage and passes its output to the next stage, unless it writes results or otherwise changes the flow.

### Q168. What is the difference between `find()` and `aggregate()`?
**Answer:** `find()` retrieves documents using filters, projection, sorting, and limits. `aggregate()` supports multi-stage transformations such as grouping, joining, array expansion, computed fields, and analytics. Use the simplest operation that solves the task.

### Q169. What does `$match` do?
**Answer:** `$match` filters pipeline documents using query conditions. It is often placed early so later stages process fewer documents. An early `$match` may use indexes on the source collection.

### Q170. What does `$project` do?
**Answer:** `$project` controls which fields are included, excluded, or computed in the pipeline output. It can reshape documents and calculate output expressions.

### Q171. What does `$set` do in an aggregation pipeline?
**Answer:** `$set` adds new fields or overwrites existing fields with computed values. It is an alias of `$addFields` in aggregation pipelines. Do not confuse it with the `$set` update operator, even though the spelling is the same.

### Q172. What does `$group` do?
**Answer:** `$group` combines documents by a grouping key and calculates aggregate values. The `_id` field defines the group key; use `_id: "$city"` to group patients by city or `_id: null` to produce one overall group.

### Q173. What does `$sum` do?
**Answer:** Inside `$group`, `$sum` adds numeric values or counts documents with `$sum:1`. For example, `{total:{$sum:1}}` counts how many documents are in each group.

### Q174. What does `$avg` do?
**Answer:** `$avg` calculates the arithmetic mean of numeric values in a group. It can calculate the average consultation fee by doctor specialization.

### Q175. What do `$min` and `$max` do?
**Answer:** They return the minimum and maximum values in a group or expression context, according to MongoDB's comparison behavior for the relevant values.

### Q176. What do `$push` and `$addToSet` do inside `$group`?
**Answer:** `$push` collects every input value into an array, preserving duplicates. `$addToSet` collects unique values into an array. The order of an `$addToSet` result is not guaranteed.

### Q177. What do `$first` and `$last` do?
**Answer:** They select the first or last value encountered in each group. To make “first” or “last” meaningful, sort the documents before grouping in the required order.

### Q178. What does `$sort` do in a pipeline?
**Answer:** `$sort` orders pipeline documents by specified fields. A sort after grouping orders summary results; an initial sort may use a source index when compatible.

### Q179. What does `$limit` do in a pipeline?
**Answer:** `$limit` restricts the number of documents passed to later stages. It is often used after `$sort` to obtain a top-N result.

### Q180. What does `$skip` do in a pipeline?
**Answer:** `$skip` discards a specified number of documents. It is used for pagination but can be inefficient for large offsets, similar to cursor `skip()`.

### Q181. What does `$unwind` do?
**Answer:** `$unwind` deconstructs an array field and outputs one document for each array element. It is useful for counting individual medical conditions, medicines, tags, or event items.

### Q182. What is the risk of using `$unwind`?
**Answer:** `$unwind` can multiply the number of documents in the pipeline. If one document has ten array elements, it may produce ten pipeline documents. This changes counts and can increase work, so use it only when element-level processing is needed.

### Q183. What does `$lookup` do?
**Answer:** `$lookup` performs a left outer join with another collection in the same database and adds matching foreign documents as an array field. It is used when related data is stored separately.

### Q184. What does `$count` do?
**Answer:** `$count` outputs a document containing the number of documents that reached that point in the pipeline. It is useful after filtering.

### Q185. What does `$sortByCount` do?
**Answer:** `$sortByCount` groups documents by an expression, counts each group, and sorts groups by count descending. It is shorthand for a `$group` followed by a `$sort`.

### Q186. What does `$facet` do?
**Answer:** `$facet` runs multiple sub-pipelines over the same input documents and returns their results in separate arrays in one output document. It is useful for producing several dashboard statistics from one filtered input set.

### Q187. What does `$bucket` do?
**Answer:** `$bucket` groups documents into ranges using specified boundaries, such as age groups 0–18, 19–40, and 41–60. It is useful for histograms and range-based analytics.

### Q188. What is the difference between `$group` and `$project`?
**Answer:** `$project` reshapes each document individually. `$group` combines multiple documents into summary documents based on a key. `$project` does not itself combine records into groups.

### Q189. Why should `$match` generally be placed early?
**Answer:** An early filter reduces the number of documents processed by later pipeline stages and may use an index on the collection. However, stage order must preserve the intended meaning; some filters depend on fields created later.

### Q190. Can aggregation pipelines use indexes?
**Answer:** Yes. Indexes can help stages that access the source collection, particularly an initial `$match` and compatible `$sort`. Later transformations may not use indexes on computed fields. Inspect the explain plan rather than assuming.

### Q191. What does `aggregate()` return?
**Answer:** It returns a cursor over the pipeline results. In `mongosh`, you can iterate it, use `toArray()` for small result sets, or use cursor methods.

### Q192. How do you count patients per city?
**Answer:** Match any required patient subset, then group by `$city` and use `{count:{$sum:1}}`. A final sort can arrange cities by count.

### Q193. How do you find total appointments for each doctor?
**Answer:** Group the appointments collection by `$doctor_id` and calculate `{totalAppointments:{$sum:1}}`. If the examiner asks for the doctor's name, join the grouped result with the doctors collection using `$lookup`.

### Q194. How do you calculate department-wise revenue?
**Answer:** Match billing documents that represent successfully paid transactions, join department or appointment details if needed, group by department, and sum the amount paid. State clearly whether the task means billed amount, collected amount, or net revenue.

### Q195. How do you calculate average consultation fee by specialization?
**Answer:** Join appointments to doctors if the fee is stored on appointments or doctors, then group by doctor specialization and use `$avg` on the correct fee field. Explain which source is authoritative for the historical fee.

### Q196. How do you find the most common medical condition?
**Answer:** If conditions are stored in an array, unwind the array, group by each condition, count occurrences, sort descending by count, and limit to one result.

### Q197. How do you find the top five doctors by completed appointments?
**Answer:** Match `status: "Completed"`, group by `doctor_id`, count appointments, sort count descending, limit to five, and optionally use `$lookup` to display doctor names.

### Q198. How do you group appointments by day?
**Answer:** Use `$dateToString` or a date expression to derive a day key from `appointment_date`, then group by that key and count the appointments. Confirm the desired timezone because dates are stored as UTC instants.

### Q199. How do you group appointments by month?
**Answer:** Group using year and month components or a formatted year-month string derived from `appointment_date`. Grouping by both year and month prevents November 2025 and November 2026 from being combined accidentally.

### Q200. What is the purpose of `$dateToString`?
**Answer:** It formats a BSON Date into a string using a specified format and can use a timezone option. It is useful for daily and monthly reports.

### Q201. What is the difference between `$lookup` and `$unwind`?
**Answer:** `$lookup` adds matching documents from another collection as an array. `$unwind` expands an array into separate pipeline documents. They are often used together when a report needs one output row per joined match.

### Q202. How can you keep documents with no match after `$lookup` and `$unwind`?
**Answer:** Use `$unwind` with `preserveNullAndEmptyArrays: true`. Otherwise, documents whose join array is empty may be removed from the pipeline.

### Q203. What is a pipeline expression?
**Answer:** It is an expression evaluated within a pipeline stage, such as field references (`"$age"`), arithmetic, conditional expressions, string operations, date operations, or array expressions.

### Q204. What is the difference between a field reference and a string literal in aggregation?
**Answer:** A string beginning with `$`, such as `"$age"`, is interpreted as a field path reference in expression contexts. A literal string can be written directly when it does not start with `$`, or explicitly wrapped in `$literal` when necessary.

### Q205. What is `$cond`?
**Answer:** `$cond` is a conditional aggregation expression. It evaluates a condition and returns one value when true and another when false. It can categorize or calculate values based on conditions.

### Q206. What does `$ifNull` do?
**Answer:** `$ifNull` returns a fallback expression when an input is null or missing. It is useful when aggregating documents with optional fields.

### Q207. What is the difference between `$out` and `$merge`?
**Answer:** Both write aggregation results to a collection. `$out` replaces the target collection with pipeline output. `$merge` supports more flexible merge or replacement behavior for matching output documents. They are write stages and should be used carefully.

### Q208. What are common aggregation mistakes?
**Answer:** Common mistakes include grouping on the wrong field, forgetting `$unwind` for array elements, counting after an unintended one-to-many join, summing the wrong financial field, omitting a year from a monthly grouping key, and using `$limit` before sorting when the task asks for the top results.

---

## 10. Advanced querying and text search

### Q209. What is MongoDB text search?
**Answer:** Text search uses a text index to search indexed string content with tokenization and language-aware features. A query uses `$text` and `$search`. It is suitable for basic full-text search, not every fuzzy-search or relevance-ranking use case.

### Q210. How do you create a text index?
**Answer:** Use a text index on the intended fields, for example `db.medical_records.createIndex({diagnosis:"text",notes:"text"})`. MongoDB generally permits one text index per collection, although that index can cover multiple fields.

### Q211. How do you search using `$text`?
**Answer:** Use `db.medical_records.find({$text:{$search:"diabetes treatment"}})`. The collection must have a compatible text index. The exact search behavior depends on tokenization, language, and options.

### Q212. What is a text score?
**Answer:** It is a relevance score computed for text-search results. It can be included in the projection using the `$meta: "textScore"` expression and used for sorting.

### Q213. Can a text index be used for a prefix search like a regex?
**Answer:** No. Text search and regular expressions have different semantics. A text index tokenizes words; regex searches for character patterns. Choose based on the required search behavior.

### Q214. What is `$lookup` in a real application?
**Answer:** It lets a report combine collections, such as appointments with patient names or doctors. It resembles a left outer join, but schema design should still minimize unnecessary joins for high-volume access patterns.

### Q215. Can `$lookup` join on fields other than `_id`?
**Answer:** Yes. It can join a local field to a foreign field, such as `appointments.patient_id` to `patients.patient_id`. The fields should have compatible values and types; indexing the foreign join field can be important for performance.

### Q216. What happens if the local and foreign join keys have different data types?
**Answer:** They generally do not match just because their displayed values look similar. For example, the string `"101"` is not the same value as the number `101`. Keep key types consistent or explicitly transform values when appropriate.

### Q217. What is `hint()`?
**Answer:** `hint()` asks MongoDB to use a specified index for an operation. It can help test or diagnose index behavior, but forcing an unsuitable index can make a query slower. The normal query planner should generally choose the plan.

### Q218. What is `distinct()` useful for in analysis?
**Answer:** It can retrieve unique values such as city names or specializations. For more complex grouped metrics, aggregation with `$group` is generally more flexible.

---

## 11. Transactions and ACID properties

### Q219. What is a transaction?
**Answer:** A transaction is a group of operations treated as one logical unit. In a multi-document transaction, either all the changes commit or the transaction aborts and its changes are rolled back.

### Q220. What does ACID stand for?
**Answer:** Atomicity, Consistency, Isolation, and Durability. These describe transaction properties: all-or-nothing changes, valid state transitions, isolation from concurrent work, and persistence after commit according to configured durability guarantees.

### Q221. Explain atomicity with a hospital example.
**Answer:** When booking an appointment and recording its payment, the system may need to update the appointment collection and billing collection. If the billing step fails, the appointment booking should not be left half-completed. A transaction can make both writes commit together or abort together.

### Q222. Are all MongoDB writes atomic?
**Answer:** A write to a single document is atomic, including updates to that document's nested fields and arrays. Multi-document or multi-collection workflows need a transaction when they must be all-or-nothing.

### Q223. Does every MongoDB application need multi-document transactions?
**Answer:** No. A well-designed document model can often keep related updates within one document, which is simpler and usually more efficient. Use a distributed transaction when atomicity across multiple documents is genuinely required.

### Q224. What deployments support multi-document transactions?
**Answer:** Multi-document transactions are supported on replica sets and sharded clusters. A standalone server does not provide multi-document transaction support. Confirm topology and version before demonstrating them.

### Q225. What is a session in MongoDB?
**Answer:** A session groups related operations and carries context such as transaction state. In `mongosh`, a session can be created using `db.getMongo().startSession()` and used to start, commit, or abort a transaction.

### Q226. What do `startTransaction()`, `commitTransaction()`, and `abortTransaction()` do?
**Answer:** `startTransaction()` begins the transaction, `commitTransaction()` attempts to make all transaction changes permanent, and `abortTransaction()` discards the uncommitted changes.

### Q227. What happens if an error occurs during a transaction?
**Answer:** The application should handle the error and determine whether to retry the transaction or abort it. Some transient failures can be retried according to MongoDB's transaction guidance and driver behavior. Do not assume that every error should be blindly retried.

### Q228. What is a write conflict?
**Answer:** A write conflict occurs when concurrent operations interfere with the same data or transaction snapshot in a way MongoDB cannot resolve as a simple concurrent write. The transaction may be aborted and may need to be retried.

### Q229. What is the difference between a transaction and a backup?
**Answer:** A transaction ensures a group of operations is applied atomically. A backup is a recoverable copy of data. A committed transaction does not protect against later accidental deletion or corruption; backups are still necessary.

### Q230. What is read concern?
**Answer:** Read concern controls the consistency and isolation guarantees for data returned by reads. Examples include `local`, `majority`, and `snapshot`, with availability and semantics depending on operation and deployment.

### Q231. What is write concern?
**Answer:** Write concern specifies the level of acknowledgment requested for write operations, such as acknowledgment from the primary or from a majority of replica-set members. Stronger acknowledgment can improve durability guarantees but may add latency.

### Q232. What is the meaning of `w: "majority"`?
**Answer:** It asks MongoDB to wait for the write to be acknowledged by a majority of the voting data-bearing replica-set members under the configured write-concern semantics. It is commonly used when stronger acknowledgment is required.

### Q233. Should a transaction be kept open for a long time?
**Answer:** No. Transactions should be short and focused because long-running transactions consume resources, can increase contention, and can interact poorly with storage and replication limits. Perform slow external work outside the transaction where possible.

### Q234. Can you call an external payment gateway inside a MongoDB transaction and make it atomic with MongoDB?
**Answer:** No database transaction can make an unrelated external payment provider part of the same atomic commit automatically. The application needs a reliable workflow such as idempotency keys, payment-state transitions, and compensating actions or a saga pattern.

---

## 12. Replication and replica sets

### Q235. What is replication?
**Answer:** Replication maintains copies of the same dataset on multiple MongoDB servers. It improves redundancy and availability and is implemented through replica sets in self-managed MongoDB deployments.

### Q236. What is a replica set?
**Answer:** A replica set is a group of `mongod` instances that maintain the same data. It normally has one primary and one or more secondary members, with optional special members such as an arbiter.

### Q237. What is the primary node?
**Answer:** The primary receives writes from clients and records changes in the oplog. At a given time, the replica set has one primary for normal write processing.

### Q238. What is a secondary node?
**Answer:** A secondary replicates operations from the primary's oplog and applies them to maintain its own copy of the dataset. Depending on read preference, clients may read from secondaries, but those reads can be stale.

### Q239. What is an oplog?
**Answer:** The oplog, or operations log, is a special capped collection that records data-changing operations for replication. Secondary members read and apply oplog entries to catch up with the primary.

### Q240. Is replication synchronous or asynchronous?
**Answer:** Replication from primary to secondaries is generally asynchronous. A secondary can lag behind the primary, so a read from a secondary may not immediately reflect a recent write.

### Q241. What is an election?
**Answer:** An election is the process by which eligible replica-set members select a new primary when the current primary is unavailable or steps down. Voting configuration and network reachability affect the outcome.

### Q242. What is automatic failover?
**Answer:** Automatic failover is the process of electing a new primary after the old primary becomes unavailable. Applications must tolerate brief interruptions and reconnect or retry appropriate operations.

### Q243. What is an arbiter?
**Answer:** An arbiter participates in replica-set elections but does not store a copy of the data. It can help achieve an election majority in certain configurations, but it does not provide data redundancy and is not a substitute for a data-bearing secondary.

### Q244. What is replication lag?
**Answer:** Replication lag is the delay between an operation being applied on the primary and being applied on a secondary. Excessive lag can cause stale secondary reads and can complicate recovery or failover behavior.

### Q245. What is read preference?
**Answer:** Read preference determines which replica-set members can serve read operations. The default is generally `primary`; modes such as `secondary` or `primaryPreferred` can route reads differently, with consistency trade-offs.

### Q246. Can a secondary accept writes?
**Answer:** A normal secondary does not accept ordinary application writes as a primary does. Writes are routed to the primary. A secondary can become primary after an election.

### Q247. Is a replica set a backup?
**Answer:** No. Replication copies changes, including accidental deletes or unwanted updates. A backup is a separate recoverable copy used for restoration. Production systems need a backup and restore strategy in addition to replication.

### Q248. How many members are recommended for a resilient replica set?
**Answer:** A common production design uses three data-bearing voting members, often spread across failure domains. The exact design depends on availability, cost, latency, and operational requirements. A three-process local lab can demonstrate the concept but is not equivalent to production infrastructure.

### Q249. What is the difference between a replica set and a sharded cluster?
**Answer:** A replica set replicates the same data across members for availability. A sharded cluster partitions data across shards for horizontal scale; each shard is commonly itself a replica set for availability.

---

## 13. Sharding fundamentals

### Q250. What is sharding?
**Answer:** Sharding is MongoDB's method of distributing a collection's data across multiple shards. It supports horizontal scaling of data storage and workload when a single server is insufficient.

### Q251. What is a shard?
**Answer:** A shard is a data-bearing component of a sharded cluster. In a typical production design, each shard is a replica set rather than a single standalone server.

### Q252. What is `mongos`?
**Answer:** `mongos` is the query router for a sharded cluster. Applications connect to `mongos`, which routes operations to the appropriate shard or shards based on cluster metadata and the query.

### Q253. What are config servers?
**Answer:** Config servers store metadata about the sharded cluster, including information needed to route queries and manage data distribution. In modern production deployments, they run as a config server replica set.

### Q254. What is a shard key?
**Answer:** A shard key is the field or fields MongoDB uses to partition a sharded collection's data. Its distribution and query characteristics strongly affect scalability and performance.

### Q255. What makes a good shard key?
**Answer:** A good shard key should distribute data and writes effectively, have sufficient cardinality, avoid problematic hotspots, and align with common query patterns. No single shard key is optimal for every workload.

### Q256. What is cardinality in shard-key design?
**Answer:** It is the number of distinct values the key can take. Very low-cardinality keys can limit distribution because there are only a few key values or ranges to distribute. Cardinality must be considered with frequency and workload patterns.

### Q257. What is a hotspot?
**Answer:** A hotspot occurs when a disproportionate share of writes or reads is directed to one shard or a small subset of shards. A poorly chosen shard key can concentrate traffic instead of distributing it.

### Q258. What is range-based sharding?
**Answer:** Range-based sharding partitions data according to ranges of shard-key values. It can support range queries efficiently when data and key distribution are suitable, but monotonically increasing keys can create write hotspots in some workloads.

### Q259. What is hashed sharding?
**Answer:** Hashed sharding distributes data based on a hash of the shard-key value. It can improve distribution for some monotonically increasing or uneven keys, but range queries on the original key may require scatter-gather access.

### Q260. What is targeted routing?
**Answer:** Targeted routing means the query contains enough shard-key information for `mongos` to route it to the relevant shard or subset of shards. It is generally more efficient than sending the query to every shard.

### Q261. What is scatter-gather?
**Answer:** Scatter-gather is when a query must be sent to multiple or all shards because it cannot be targeted using the shard key. The router combines the results. It can be more expensive than targeted access.

### Q262. Does sharding automatically make every query faster?
**Answer:** No. Sharding helps distribute data and workload, but poor shard-key design, scatter-gather queries, network overhead, and imbalanced data can hurt performance. It adds operational complexity.

### Q263. When would HospitalDB need sharding?
**Answer:** Only when the hospital network's data volume or throughput exceeds what a properly sized replica set can handle and the workload can be partitioned effectively. A small hospital database does not need sharding merely because the feature exists.

### Q264. Can replication and sharding be used together?
**Answer:** Yes. A sharded cluster commonly uses replica sets for each shard and for config servers. Sharding distributes the dataset; replication provides redundancy and availability within each replica set.

---

## 14. Performance optimization and query profiling

### Q265. What is query optimization?
**Answer:** Query optimization is improving query execution so it uses fewer resources or returns results faster while preserving correctness. It includes indexing, query redesign, reducing result size, improving schema design, and measuring execution plans.

### Q266. What is `explain()`?
**Answer:** `explain()` returns information about how MongoDB plans or executes an operation. It helps identify stages such as collection scans, index scans, document fetches, and sorts.

### Q267. What does `executionStats` mean?
**Answer:** `explain("executionStats")` executes the winning plan and returns execution statistics, including metrics such as documents examined and returned, keys examined, and execution time. It is useful for comparing plans before and after optimization.

### Q268. What is `COLLSCAN`?
**Answer:** `COLLSCAN` means collection scan. MongoDB examines documents in the collection to find matches. It may be acceptable for small collections or queries that return much of the data, but can be costly for selective queries on large collections.

### Q269. What is `IXSCAN`?
**Answer:** `IXSCAN` means index scan. MongoDB scans index entries to locate matching keys. It often reduces document examination, but an index scan is not automatically faster in every case.

### Q270. What is `FETCH` in an explain plan?
**Answer:** `FETCH` indicates MongoDB retrieves full documents after using an index to identify candidate records. A covered query may avoid fetching full documents when all required information is in the index.

### Q271. What is `totalDocsExamined`?
**Answer:** It is the number of documents examined during execution. Comparing it with `nReturned` helps identify queries that examine many documents to return only a few.

### Q272. What is `totalKeysExamined`?
**Answer:** It is the number of index keys examined during execution. A very large number of keys examined relative to returned results can indicate an inefficient index or query pattern.

### Q273. What is the first step in optimizing a slow query?
**Answer:** Reproduce the query, inspect its filter, sort, projection, and result size, and run `explain("executionStats")`. Do not create random indexes before understanding the actual execution plan and workload.

### Q274. How do you compare a query before and after index creation?
**Answer:** Run `explain("executionStats")` before creating the index, record the winning plan and examined counts, create the appropriate index, and run the same query again. Compare plan stages and workload-relevant metrics. Timing alone can vary due to caching and system load.

### Q275. What is the database profiler?
**Answer:** The database profiler records database operations according to a configured profiling level and slow-operation threshold. It can help identify slow queries, but profiling adds overhead and should be configured carefully.

### Q276. What are common reasons for a slow MongoDB query?
**Answer:** Missing or unsuitable indexes, low-selectivity filters, collection scans on large collections, inefficient sorts, large result sets, unbounded arrays, expensive joins, excessive pipeline stages, network latency, resource contention, or an overloaded server.

### Q277. How can projection improve performance?
**Answer:** Projection reduces the amount of data returned to the client and can reduce network transfer and decoding work. When it is covered by an index, MongoDB may avoid fetching full documents.

### Q278. How can limit improve performance?
**Answer:** A suitable limit can stop the operation from returning or processing more results than needed. Combined with a compatible index and sort, it can make top-N queries efficient.

### Q279. Why is indexing a write-heavy collection not free?
**Answer:** Every index must be maintained when indexed values are inserted or changed. Additional indexes increase write work, memory use, and storage use, so index choices involve read/write trade-offs.

### Q280. What is the difference between query latency and throughput?
**Answer:** Latency is the time taken by an individual operation. Throughput is the number of operations completed per unit of time. An optimization may improve one without improving the other, so both can matter.

### Q281. What should you do if an index exists but MongoDB still uses `COLLSCAN`?
**Answer:** Check that the query predicates and sort match the index pattern, inspect index selectivity and collation, compare estimated costs, and verify the collection size and returned fraction. The planner may correctly choose a collection scan when it is cheaper.

---

## 15. Backup, restore, and basic database administration

### Q282. What is a backup?
**Answer:** A backup is a recoverable copy of database data made so that the system can be restored after data loss, corruption, accidental deletion, or infrastructure failure.

### Q283. What is the difference between backup and replication?
**Answer:** Replication maintains current copies for availability and failover. Backups preserve recoverable states. Replication can copy accidental changes or deletions, so it does not replace backups.

### Q284. What is `mongodump`?
**Answer:** `mongodump` is a MongoDB Database Tools utility that exports data from a MongoDB deployment into a binary dump format suitable for restore with `mongorestore`.

### Q285. What is `mongorestore`?
**Answer:** `mongorestore` imports data from a dump created by `mongodump` into a MongoDB deployment. It is commonly used for database recovery or migration.

### Q286. What is `mongoexport`?
**Answer:** `mongoexport` exports collection data to JSON or CSV. It is useful for data interchange, but it is not a full-fidelity backup mechanism for every BSON type and database feature.

### Q287. What is `mongoimport`?
**Answer:** `mongoimport` imports supported JSON, CSV, or TSV data into a collection. It is useful for loading sample datasets or transferring tabular data.

### Q288. What is the difference between `mongodump` and `mongoexport`?
**Answer:** `mongodump` is intended for backup and restore with MongoDB tools. `mongoexport` creates a data interchange representation such as JSON or CSV. Use dump/restore for backups, not export/import as a substitute for every backup requirement.

### Q289. How can you back up one database?
**Answer:** From a system terminal, use `mongodump --db HospitalDB --out ./backup`. The exact command may need connection options or authentication depending on the server configuration.

### Q290. How can you restore a database dump?
**Answer:** Use `mongorestore` with the dump directory, for example `mongorestore --nsInclude="HospitalDB.*" ./backup`. Verify the dump structure and target deployment first; options such as `--drop` can delete existing target data.

### Q291. What is point-in-time recovery?
**Answer:** Point-in-time recovery is restoring a database to a chosen moment rather than only to the time of a full backup. It generally requires an appropriate backup strategy and retained operation history or managed-service capability.

### Q292. What is a database migration?
**Answer:** A migration is a controlled change to the database structure or data, such as adding a field, changing a type, or creating an index. Migrations should be tested, repeatable, and planned with backward compatibility and rollback in mind.

---

## 16. Security: authentication and authorization

### Q293. What is authentication?
**Answer:** Authentication verifies who is connecting, for example by checking a username and password or another supported identity mechanism.

### Q294. What is authorization?
**Answer:** Authorization determines what an authenticated user is allowed to do. MongoDB uses role-based access control to assign privileges to users.

### Q295. What is the difference between authentication and authorization?
**Answer:** Authentication answers “Who are you?” Authorization answers “What are you allowed to do?” A user can authenticate successfully but still be denied access to a particular database or operation.

### Q296. What is RBAC?
**Answer:** Role-based access control assigns privileges through roles. Instead of granting every permission separately, administrators give users roles appropriate to their job responsibilities.

### Q297. What is the principle of least privilege?
**Answer:** Users and applications should receive only the permissions required for their tasks. A reporting account should not have full administrative rights, and an application should not connect as the root administrator.

### Q298. What is the `readWrite` role?
**Answer:** It is a built-in MongoDB role that generally allows reading and writing data in the database on which it is granted. It does not grant all administrative privileges.

### Q299. What is the `read` role?
**Answer:** It grants read access to data in the specified database. It is appropriate for applications or analysts that must view records but should not modify them.

### Q300. What is the `dbAdmin` role?
**Answer:** It grants certain database-administration privileges, such as managing indexes and inspecting database metadata, but it is not equivalent to the full root role.

### Q301. What is the `root` role?
**Answer:** `root` is a powerful built-in administrative role with broad privileges across the deployment. It should be restricted to trusted administrators and not used as the routine application account.

### Q302. Does MongoDB have a universal default username and password?
**Answer:** No. Credentials depend on how the deployment was configured. A fresh local installation may allow localhost access before authentication is enabled, while a secured or managed deployment requires configured credentials. Never assume a universal login.

### Q303. What is the localhost exception?
**Answer:** In a self-managed MongoDB deployment with access control enabled and no users or roles yet configured, a localhost-only exception can allow an administrator to create the first user. It is restricted to localhost and is not a general remote-access bypass. Follow the official setup procedure for the installed version.

### Q304. Why should passwords not be hard-coded in an application source file?
**Answer:** Source code can be committed, copied, or exposed. Credentials should be stored in secure configuration or a secret manager, not placed directly in source control. Rotate any credential that may have been exposed.

### Q305. What is TLS?
**Answer:** TLS encrypts network communication and helps protect data in transit between clients and MongoDB servers. Production deployments should use appropriate transport security along with authentication and network controls.

### Q306. Why should MongoDB not be exposed openly to the internet?
**Answer:** Public exposure increases the attack surface. A secure deployment restricts network access, enables authentication and authorization, uses TLS, applies updates, protects credentials, and monitors access.

### Q307. What is the difference between an administrator user and an application user?
**Answer:** An administrator manages deployment or database configuration and may have broad privileges. An application user receives only the data permissions necessary for the application, such as read/write access to `HospitalDB`.

---

## 17. Monitoring, administration, and deployment considerations

### Q308. What is monitoring?
**Answer:** Monitoring is continuously observing the health and behavior of a database deployment. It includes availability, CPU and memory, disk capacity, query latency, connections, replication lag, errors, and resource utilization.

### Q309. What is `db.serverStatus()`?
**Answer:** It returns server status metrics about the MongoDB process, such as memory, connections, operations, storage, and other subsystem statistics. The exact fields depend on version and permissions.

### Q310. What is `db.stats()`?
**Answer:** It returns statistics about the current database, including data size, storage size, object count, and index size. It provides a database-level overview.

### Q311. What is `db.collection.stats()`?
**Answer:** It returns statistics about a collection, including document count, storage information, and index statistics. Some statistics are estimates or depend on storage-engine implementation.

### Q312. What is `currentOp()` used for?
**Answer:** It reports information about in-progress operations and can help administrators inspect long-running or blocked work. Access may require administrative privileges.

### Q313. What is deployment planning?
**Answer:** Deployment planning means deciding the environment, topology, resources, network, security, backup, monitoring, upgrades, and disaster-recovery approach for the database. A local classroom setup is not automatically production-ready.

### Q314. What factors should be considered before deploying MongoDB?
**Answer:** Workload size, read/write ratio, availability target, storage capacity, network latency, security, backups, monitoring, scaling approach, version support, maintenance windows, and recovery objectives.

### Q315. What is high availability?
**Answer:** High availability is the ability of a system to continue providing service despite certain failures. In MongoDB, replica sets support high availability through redundancy and automatic primary election, subject to topology and network conditions.

### Q316. What is disaster recovery?
**Answer:** Disaster recovery is the plan and capability to restore service and data after a major incident. It includes backups, recovery procedures, infrastructure readiness, tested restore steps, and defined recovery time and recovery point objectives.

### Q317. What is RPO?
**Answer:** Recovery Point Objective is the maximum acceptable amount of data loss measured in time. For example, an RPO of 15 minutes means the organization aims not to lose more than 15 minutes of data after a failure.

### Q318. What is RTO?
**Answer:** Recovery Time Objective is the target time within which a service should be restored after a disruption.

### Q319. Why should a backup restore be tested?
**Answer:** A backup file is useful only if it can be restored correctly. Restore tests verify that the backup is valid, credentials and tools work, required indexes and data are present, and the recovery procedure meets the target time.

---

## 18. MongoDB integration with applications

### Q320. How does an application connect to MongoDB?
**Answer:** An application uses a MongoDB driver for its programming language and a connection URI. The driver manages connections and exposes database and collection operations to application code.

### Q321. What is a connection string or URI?
**Answer:** It is a formatted address containing connection information such as scheme, hosts, port or DNS seed list, database, and optional connection options or credentials. Secrets should not be exposed in source code or logs.

### Q322. What is a MongoDB driver?
**Answer:** A driver is a library that lets an application communicate with MongoDB using the database wire protocol. Drivers exist for languages such as JavaScript/Node.js, Python, Java, C#, and others.

### Q323. Should a web application connect to MongoDB using `mongosh`?
**Answer:** No. `mongosh` is an interactive administration and development shell. Applications should use an official driver or a framework integration designed for application execution.

### Q324. What is connection pooling?
**Answer:** Connection pooling reuses a managed set of connections instead of opening a new database connection for every request. It reduces connection setup overhead and controls the number of concurrent connections.

### Q325. Why should application input be validated?
**Answer:** Validation checks that incoming values have the correct type, format, range, and allowed values before they reach business logic or the database. Database schema validation provides an additional defensive layer.

### Q326. Why should an application not build query filters by blindly concatenating user input?
**Answer:** Unsafe construction can create injection vulnerabilities or unintended query logic. Use driver query objects, validate and normalize inputs, and avoid treating arbitrary user-supplied objects as trusted MongoDB operators.

### Q327. What is an API's role in a MongoDB-based system?
**Answer:** The API exposes application operations, validates requests, applies business rules, authenticates users, performs database operations through a driver, and returns appropriate responses. The database should not be exposed directly to an untrusted browser client.

### Q328. What would a basic hospital application architecture look like?
**Answer:** A client interface communicates with a backend API. The backend authenticates and authorizes requests, validates data, uses a MongoDB driver to access HospitalDB, and returns results. Monitoring, logging, backups, and secure deployment support the system operationally.

---

# Part III — Case-study viva preparation

## 19. Uploaded Hospital Management case study — exact design and task coverage

### Q329. What is the objective of the Hospital Management case study?
**Answer:** To build a centralized MongoDB-based system for patient records, doctors, appointments, medical history, prescriptions, billing, and diagnostic reports. It must support efficient storage and retrieval, analytics, data consistency, and advanced features such as indexing, transactions, replication, and performance optimization.

### Q330. What is the database name specified in the case study?
**Answer:** The required database name is `HospitalDB`.

### Q331. Which collections are specified in the case study?
**Answer:** Seven collections are specified: `patients`, `doctors`, `appointments`, `medical_records`, `prescriptions`, `billing`, and `departments`.

### Q332. What is stored in the `patients` collection?
**Answer:** Patient personal and contact information, including the sample fields `patient_id`, `name`, `age`, `gender`, `city`, `contact`, `medical_history`, and `registered_date`.

### Q333. What is stored in the `doctors` collection?
**Answer:** Doctor profile information such as `doctor_id`, `name`, `specialization`, `experience`, `consultation_fee`, and `department`.

### Q334. What is stored in the `appointments` collection?
**Answer:** Appointment-specific information such as `appointment_id`, `patient_id`, `doctor_id`, `appointment_date`, `status`, and `consultation_fee`.

### Q335. Why do appointments store both `patient_id` and `doctor_id`?
**Answer:** An appointment relates a patient to a doctor. Storing both identifiers makes it possible to retrieve a patient's appointments, a doctor's schedule, or appointment records for a particular date. It also avoids embedding a full copy of both profiles in every appointment.

### Q336. Why might `consultation_fee` be stored in the appointment document even though the doctor has a fee field?
**Answer:** It can preserve a snapshot of the fee charged at booking time. If the doctor's current consultation fee changes later, historical appointment or billing records should usually retain the original agreed amount.

### Q337. Which basic CRUD tasks does the HospitalDB case study ask for?
**Answer:** Create the database and collections, insert at least ten patients and doctor records, update a patient's contact number, delete cancelled appointments, find Delhi patients, find patients older than 40, and find doctors with more than ten years of experience.

### Q338. Which advanced query tasks are explicitly included?
**Answer:** Find patients with Diabetes, retrieve appointments in a date range, find doctors whose consultation fee is between ₹500 and ₹1,000, demonstrate `$in`, `$nin`, `$and`, `$or`, `$not`, use regex search, and query arrays for patients with multiple conditions.

### Q339. Which aggregation reports are explicitly required?
**Answer:** Patient count by city, appointments handled by each doctor, department-wise hospital revenue, average consultation fee by specialization, most frequently diagnosed condition, and top five doctors by completed appointments.

### Q340. Which index and performance tasks are explicitly required?
**Answer:** Create an index on `patient_id`, create a compound index on `doctor_id` and `appointment_date`, run `explain("executionStats")`, compare `COLLSCAN` with `IXSCAN`, identify and optimize slow queries, and demonstrate a covered query.

### Q341. Which advanced MongoDB concepts are explicitly required?
**Answer:** Create a text index for medical-record search, use `$lookup` to combine patients and appointments, implement a transaction for appointment booking and payment processing, demonstrate replica-set primary/secondary replication, explain sharding, add schema validation, and use change streams to monitor new appointment registrations.

### Q342. What dashboard indicators does the case study suggest?
**Answer:** Total registered patients, daily and monthly appointments, department-wise revenue, doctor-wise appointment statistics, most common medical conditions, and pending versus completed appointments.

### Q343. How would you design the patient–appointment relationship?
**Answer:** Use separate `patients` and `appointments` collections. Each appointment stores a `patient_id` reference. This supports many appointments per patient without growing the patient document indefinitely. Add an index on `patient_id` and potentially a compound index with appointment date.

### Q344. How would you design the doctor–appointment relationship?
**Answer:** Use a separate `doctors` collection and store `doctor_id` in each appointment. This supports a doctor having many appointments and allows the doctor profile to be maintained separately. Index `{doctor_id:1, appointment_date:1}` for schedule queries.

### Q345. How would you retrieve a patient's appointments with patient details?
**Answer:** Start from `patients` or `appointments` and use `$lookup` with `patient_id` as the local and foreign join key. If starting from appointments, join `appointments.patient_id` to `patients.patient_id` and use `$unwind` if the report needs a single patient object per row.

### Q346. How would you avoid counting appointments twice after a `$lookup`?
**Answer:** Understand the join cardinality and the shape of the resulting array. If one appointment is supposed to match one patient, ensure the patient key is unique. Do not unwind other arrays or multiply rows before counting unless the intended metric is at the expanded-element level.

### Q347. How would you calculate department revenue accurately?
**Answer:** Identify the authoritative financial collection and payment status. Sum amounts actually collected for successful payments, not cancelled or pending invoices. Join to the department through a doctor or appointment only if the billing document does not already store the department identifier. State whether the metric is gross billed, paid, refunded, or net revenue.

### Q348. How would you ensure a patient's `patient_id` is unique?
**Answer:** Create a unique index on `patient_id`. Also validate the field's type and ensure the application assigns identifiers consistently.

### Q349. How would you validate an appointment document?
**Answer:** Require fields such as `appointment_id`, `patient_id`, `doctor_id`, `appointment_date`, and `status`; enforce string types for IDs and status, a date type for appointment date, a numeric type for fee, and an allowed status list such as Scheduled, Completed, and Cancelled.

### Q350. How would you monitor new appointments in real time?
**Answer:** Open a change stream on `appointments` and watch for insert events. The application can react to new bookings, for example by triggering a notification workflow. Change streams require a replica set or sharded cluster.

### Q351. What does the case study mean by “consistency during transactions”?
**Answer:** It means related changes must not be partially applied. For example, when booking an appointment and recording a payment, the workflow should not leave an appointment confirmed while its required payment record is missing if the business process requires both to succeed together.

### Q352. What is the difference between a medical record and an appointment?
**Answer:** An appointment represents a scheduled or completed visit event. A medical record stores clinical information such as diagnosis, treatment, observations, and history. One appointment may produce one or more medical records, and a patient may have many records over time.

### Q353. Why are prescriptions in a separate collection?
**Answer:** Prescriptions may contain multiple medicines, dosage instructions, dates, and links to a patient, doctor, or medical visit. Keeping them separate supports their own lifecycle and queries. A bounded list of medicines may be embedded within one prescription document.

### Q354. What is the role of the `departments` collection?
**Answer:** It stores department information and can provide a consistent department identifier and metadata. Doctors or other hospital entities can reference a department rather than duplicating all department details.

### Q355. What are possible security concerns in a hospital database?
**Answer:** Patient information is sensitive. The system should use authentication, least-privilege roles, encrypted network connections, secure secrets, restricted network access, audit and monitoring controls where available, protected backups, and appropriate retention policies.

---

## 20. Mini-project viva — E-Commerce Product Catalog

### Q356. What collections might an e-commerce catalog use?
**Answer:** Common collections include `products`, `categories`, `brands`, `customers`, `orders`, `reviews`, and possibly `inventory`. The exact design depends on whether the case focuses only on the catalog or the full shopping workflow.

### Q357. Which fields might a product document contain?
**Answer:** A product may contain `product_id`, `name`, `description`, `brand`, `category_id`, `price`, `stock`, `attributes`, `tags`, and timestamps. Attributes may be nested because different product categories can have different characteristics.

### Q358. Would you embed product reviews in the product document?
**Answer:** A small bounded set of recent reviews or a summary could be embedded, but all reviews may grow without bound and are often queried and paginated independently. A separate `reviews` collection is usually preferable for full review history.

### Q359. Which indexes would help product search?
**Answer:** A unique index on `product_id`, indexes on commonly filtered fields such as `category_id` and `brand`, a compound index based on common category/price filters and sort patterns, and a text index for basic text search if needed.

### Q360. How would you find products in a price range?
**Answer:** Use `db.products.find({price:{$gte:500,$lte:2000}})`. Add a suitable index when price-range filtering is a frequent and selective query.

### Q361. How would you update stock after a purchase?
**Answer:** Use an atomic conditional update, for example match the product ID and `stock:{$gte:quantity}`, then `$inc` stock by the negative quantity. Check `modifiedCount` or the returned document to confirm stock was available. A multi-product order may require a transaction or a carefully designed reservation workflow.

### Q362. Why should price be stored as a numeric type rather than a string?
**Answer:** Numeric types support comparisons, sorting, arithmetic, and aggregation. A string such as `"1000"` is not the same as numeric value `1000` and can produce incorrect ordering or calculations.

### Q363. How would you calculate total sales by category?
**Answer:** Use the orders or order-items collection, unwind the items array if each item is stored inside an order, join product/category data if required, then group by category and sum quantity multiplied by unit price. Preserve historical unit price in the order item.

---

## 21. Mini-project viva — Library Management Database

### Q364. Which collections might a library database contain?
**Answer:** Typical collections include `books`, `members`, `loans` or `borrowings`, `authors`, and possibly `fines` and `reservations`. A copy-level collection may be needed when the library owns multiple physical copies of one title.

### Q365. Should book copies and book titles be stored together?
**Answer:** It depends on how copies are managed. A title can describe shared bibliographic information, while individual copies have unique copy IDs and availability status. Separating them is clearer when the library tracks many copies, damage, location, or loan history per copy.

### Q366. How would you find all books by an author?
**Answer:** If author IDs are stored in a `books.authors` array, query by an author ID or use `$lookup` with the authors collection for details. Create an index on the author field or array as appropriate.

### Q367. What does a borrowing document need?
**Answer:** It can contain `loan_id`, `book_copy_id`, `member_id`, `borrow_date`, `due_date`, `return_date`, and `status`. Keeping loan records separately preserves borrowing history and avoids an unbounded loan array in a member document.

### Q368. How would you prevent lending an already borrowed copy?
**Answer:** Use a conditional atomic update on the copy's availability state, or a transaction if multiple documents must change together. Enforce uniqueness or state-transition rules appropriate to the model and handle concurrent requests safely.

### Q369. How would you calculate overdue books?
**Answer:** Query loan documents where status is still active and `due_date` is earlier than the current date/time. An index on the status and due-date pattern may help if this report is frequent.

### Q370. What is the difference between a book and a book copy?
**Answer:** A book represents a title or edition; a copy is one physical or individually tracked item available to be borrowed. A title may have many copies, each with its own availability and history.

---

## 22. Mini-project viva — IoT Sensor Data Analytics

### Q371. What is an IoT sensor data system?
**Answer:** It collects measurements from connected devices, such as temperature, humidity, pressure, or vibration sensors, and stores readings for monitoring and analysis.

### Q372. What might a sensor reading document contain?
**Answer:** It may contain `device_id`, `sensor_type`, `timestamp`, `value`, `unit`, `location`, and optional metadata. A BSON Date should be used for timestamps, and numeric values should be stored as numeric types.

### Q373. Which fields are likely to be indexed in an IoT workload?
**Answer:** Common candidates include `device_id` and `timestamp`, often as a compound index `{device_id:1,timestamp:-1}` for retrieving recent readings for one device. The exact order depends on equality, range, and sort patterns.

### Q374. Why might time-series collections be useful?
**Answer:** MongoDB time-series collections are designed for time-stamped measurements and can improve storage and query efficiency for time-series workloads. They use a time field and may use a metadata field to group measurements. Support and configuration depend on server version.

### Q375. How would you calculate average temperature per device?
**Answer:** Filter readings by sensor type and time range, then group by `device_id` and calculate the average of the measurement value with `$avg`.

### Q376. How would you find the maximum reading in each hour?
**Answer:** Filter the required time window, derive an hourly bucket using date expressions, group by device and hour, and use `$max` on the reading value. Make the timezone and time boundaries explicit.

### Q377. Why is timestamp quality important in IoT data?
**Answer:** Analytics, sorting, windows, and alerting depend on correct event times. Inconsistent formats, clock drift, incorrect timezones, or string timestamps can produce misleading reports.

### Q378. What is a retention policy?
**Answer:** A retention policy specifies how long sensor data should be retained. Old measurements may be archived or expired using a suitable lifecycle strategy, such as TTL where appropriate and supported by the collection design.

### Q379. What does high-volume ingestion mean for schema and index design?
**Answer:** The design must support efficient writes as well as queries. Excessive indexes slow ingestion, so retain indexes that support important operational and analytical queries and consider time-series features or data bucketing for the workload.

---

## 23. Mini-project viva — Social Media Analytics and User Activity

### Q380. Which collections might a social media system use?
**Answer:** Possible collections include `users`, `posts`, `comments`, `likes`, `follows`, and `activity_events`. The final design depends on whether the task emphasizes feeds, analytics, relationships, or moderation.

### Q381. Would you embed comments inside a post?
**Answer:** A small bounded set of comments could be embedded, but comments can grow without bound and are independently created, moderated, and paginated. A separate `comments` collection is generally more scalable for a full comment history.

### Q382. How would you count posts by user?
**Answer:** Group the `posts` collection by `user_id` and use `$sum:1`; then sort by count descending. Use `$lookup` if usernames or profile fields are required in the output.

### Q383. How would you calculate daily active users?
**Answer:** Filter activity events to the required day, group by `user_id` to get unique users, then count the groups. For a monthly or rolling metric, define the time window and timezone precisely.

### Q384. How could you find trending hashtags?
**Answer:** Unwind the hashtags array from posts, group by hashtag and count occurrences within a time window, sort descending, and limit to the top results. Consider whether repeated hashtags inside one post should count once or multiple times.

### Q385. Why might activity events be stored separately from user profiles?
**Answer:** Activity events are high-volume, time-oriented records with a different access and retention pattern from relatively stable user profiles. A separate collection prevents the user document from growing indefinitely.

### Q386. How might a transaction be used in a social platform?
**Answer:** A transaction may be needed when a single business operation must atomically update multiple documents, such as creating a post and recording a related state change. Many likes or feed events can instead be designed as independent idempotent operations depending on business requirements.

---

# Part IV — Scenario, comparison, and examiner follow-up questions

## 24. Design-choice and “why did you use this?” questions

### Q387. Why did you choose MongoDB for the case study?
**Answer:** The system has nested and evolving records such as medical history, prescriptions, reports, and patient profiles. MongoDB can store these naturally as documents and supports the required querying, aggregation, indexing, and deployment features. The design still uses references where data grows independently.

### Q388. Why not store the entire hospital in one collection?
**Answer:** Different entities have different lifecycles and access patterns. Storing everything in one collection creates duplication, large or irregular documents, difficult updates, and awkward queries. Separate collections provide clearer entity boundaries.

### Q389. Why not make every field a separate collection?
**Answer:** Excessive fragmentation creates unnecessary lookups and operational complexity. Related, bounded information commonly read together can be embedded. The correct model balances read efficiency, update patterns, growth, and consistency.

### Q390. Why use a separate billing collection?
**Answer:** Billing and payments have their own lifecycle, status, references, and audit requirements. A separate collection supports financial reporting and payment tracking. It can reference an appointment and preserve amounts as they were charged.

### Q391. What if a patient is deleted but appointments still reference the patient ID?
**Answer:** The application needs a defined referential-integrity policy: prevent deletion, soft-delete or anonymize the patient, archive related records, or handle dependent records through a controlled process. MongoDB references do not automatically enforce foreign-key cascade behavior.

### Q392. Does MongoDB enforce foreign keys automatically?
**Answer:** No. Storing an ID in another document is a logical reference, not a relational foreign key. The application must ensure referenced records exist and manage deletion or update policies; transactions and validation can help with specific workflows.

### Q393. What if a doctor changes department?
**Answer:** If historical reports must show the department at the time of an appointment, store a department snapshot or a department reference/version in the appointment or billing record. If reports should always show the doctor's current department, join to the current doctor profile. Clarify the business meaning before choosing.

### Q394. What if two users book the same appointment slot simultaneously?
**Answer:** A simple “check then insert” can race. Use a data model and atomic operation that enforces slot uniqueness—for example, a unique index on a canonical doctor/time-slot key—or a transaction and conditional update. The database must enforce the invariant under concurrency.

### Q395. What if a patient submits the same payment request twice?
**Answer:** Use an idempotency key or unique payment reference so repeated requests do not create duplicate payments. A transaction can protect related MongoDB writes, but it cannot alone guarantee exactly-once behavior across an external payment gateway.

### Q396. What if the examiner asks for a report but the data is in the wrong collection?
**Answer:** Identify where each required fact is stored, then use `$lookup` to join referenced data or explain the modeling change. Do not invent field names silently; state the assumption and adapt the pipeline to the actual schema.

### Q397. What if the query returns no result?
**Answer:** Check the current database and collection, field spelling and case, BSON types, exact values, date boundaries, and whether the sample data contains a matching record. A string ID and numeric ID are not equal.

### Q398. What if an update modifies zero documents?
**Answer:** Inspect the filter, confirm the record exists, verify the identifier and types, and check the update path. `matchedCount:0` means no document matched; `matchedCount:1` with `modifiedCount:0` can mean the requested value was already present.

### Q399. What if a unique index creation fails?
**Answer:** Existing documents may already contain duplicate values, or missing/null values may conflict with the intended uniqueness rule. Find and resolve duplicates, decide how missing values should behave, and then create the index.

### Q400. What if `$lookup` returns an empty array?
**Answer:** Verify the local and foreign field names, key values, BSON types, and database/collection names. Check whether the foreign document actually exists. Similar-looking string and numeric IDs do not match.

### Q401. What if aggregation count is larger than expected after `$unwind`?
**Answer:** `$unwind` creates one pipeline document per array element, so the count may now represent elements rather than original parent documents. Decide whether the task asks for parent documents, individual array elements, or unique parent records.

### Q402. What if a query is fast on sample data but slow in production?
**Answer:** Sample data may not represent production size or distribution. Review real execution plans, index selectivity, data skew, query frequency, concurrency, network and resource usage, and result volume. Test with representative data.

### Q403. Should you index every queried field?
**Answer:** Not automatically. Consider query frequency, selectivity, compound index opportunities, sort requirements, write overhead, memory, and storage. Measure the actual workload.

### Q404. What if MongoDB uses a collection scan even though an index exists?
**Answer:** The index may not match the query shape, may have poor selectivity, may not support the sort, or may cost more than scanning a small collection. Use `explain()` and inspect the winning plan rather than forcing an index without evidence.

### Q405. What if the primary node fails during a write?
**Answer:** The replica set can elect another eligible member as primary. The client may experience a temporary error and must use a suitable retry/reconnect strategy. The final outcome of an interrupted write should be checked safely, ideally using idempotent request identifiers.

### Q406. Can a secondary read always return the latest data?
**Answer:** No. Replication is asynchronous, so a secondary can lag. Read from the primary or choose appropriate read concern and read preference based on consistency requirements.

### Q407. What if a change-stream consumer is offline for a long time?
**Answer:** It may be unable to resume if the required history is no longer available in the oplog. The application needs a recovery strategy, such as re-reading a consistent state and restarting the stream, plus durable checkpoint handling.

### Q408. Is a change stream the same as polling a collection?
**Answer:** No. A change stream provides a server-supported stream of change events from a replica set or sharded cluster. Polling repeatedly runs queries and may create unnecessary load or miss changes without careful tracking.

### Q409. Is text search the same as semantic search?
**Answer:** No. MongoDB text search is token-based full-text search using a text index. Semantic search typically uses vector embeddings and similarity search. They solve different problems.

### Q410. What is the difference between a replica set and a backup strategy?
**Answer:** A replica set supports availability and redundancy; it keeps members synchronized. Backups preserve recoverable historical copies. An accidental delete can replicate to every member, so a separate backup is essential.

### Q411. What is the difference between horizontal and vertical scaling?
**Answer:** Vertical scaling adds resources to one server, such as CPU, RAM, or storage. Horizontal scaling adds more servers and distributes work or data across them. Sharding is MongoDB's horizontal partitioning approach.

### Q412. What is the difference between availability and consistency?
**Answer:** Availability concerns whether the system can respond to requests. Consistency concerns what data a read is allowed to observe and whether invariants are maintained. Distributed systems must choose and configure behavior based on the application's requirements.

### Q413. What is idempotency?
**Answer:** An operation is idempotent when repeating it produces the same intended final state as performing it once. Idempotency is important for retries after network failures, especially for appointment booking and payment workflows.

### Q414. What is a soft delete?
**Answer:** A soft delete marks a record as deleted or inactive rather than physically removing it. It can preserve history and support recovery, but every query must correctly filter inactive records and retention rules must be defined.

### Q415. What is data consistency in the context of the hospital system?
**Answer:** It means records accurately represent valid business states. For example, a completed appointment should reference a valid patient and doctor, billing totals should agree with payments under the business rules, and a medical record should be linked to the correct visit or patient.

---

## 25. Rapid-fire definitions (one- or two-sentence answers)

| Term | Viva-ready meaning |
|---|---|
| BSON | Binary document representation used by MongoDB, with richer types than JSON. |
| Document | One BSON record made of field–value pairs. |
| Collection | A group of documents. |
| `_id` | Unique document identifier within a collection; indexed automatically. |
| ObjectId | Common 12-byte BSON identifier type. |
| CRUD | Create, Read, Update, Delete. |
| Projection | Selecting which fields a query returns. |
| Cursor | A handle for iterating through query results in batches. |
| Embedded document | A nested document stored inside another document. |
| Reference | An identifier that points to a related document stored separately. |
| Denormalization | Deliberate data duplication to optimize access patterns. |
| Index | Auxiliary structure that helps queries find or order records. |
| Compound index | An index over multiple fields in a specified order. |
| Multikey index | An index that indexes array elements. |
| Unique index | An index that prevents duplicate indexed keys. |
| TTL index | An index that supports automatic expiration of eligible documents. |
| Text index | An index for token-based text search. |
| Aggregation | Multi-stage processing to transform and summarize documents. |
| `$match` | Filters pipeline documents. |
| `$project` | Shapes or computes output fields. |
| `$group` | Groups documents and calculates aggregates. |
| `$unwind` | Expands array elements into separate pipeline documents. |
| `$lookup` | Joins matching documents from another collection into an array. |
| `$facet` | Runs multiple sub-pipelines over the same input. |
| Transaction | A set of operations that commits or aborts as one logical unit. |
| ACID | Atomicity, Consistency, Isolation, Durability. |
| Replica set | A group of MongoDB processes maintaining the same dataset. |
| Primary | Replica-set member that handles normal writes. |
| Secondary | Member that replicates the primary's oplog. |
| Oplog | Operations log used for replication. |
| Election | Process to choose a new primary. |
| Replication lag | Delay before a secondary applies a primary's operation. |
| Sharding | Partitioning data across multiple shards. |
| Shard key | Field or fields used to distribute documents across shards. |
| `mongos` | Query router in a sharded cluster. |
| Config server | Stores sharded-cluster metadata. |
| `COLLSCAN` | Query plan stage that scans collection documents. |
| `IXSCAN` | Query plan stage that scans an index. |
| Covered query | Query answered entirely from an index. |
| `explain()` | Shows query planning or execution details. |
| Profiler | Records operations according to configured profiling settings. |
| Authentication | Verifying identity. |
| Authorization | Determining permitted actions. |
| RBAC | Assigning access through roles. |
| Least privilege | Granting only permissions needed for a task. |
| `mongodump` | Database Tools utility for MongoDB backup dumps. |
| `mongorestore` | Utility for restoring a dump. |
| `mongoexport` | Exports collection data as JSON or CSV. |
| `mongoimport` | Imports supported JSON, CSV, or TSV data. |
| Change stream | Server-supported stream of database change events. |
| TLS | Encryption and authentication of network transport. |
| RPO | Maximum acceptable data-loss window measured in time. |
| RTO | Target time to restore service after an outage. |

---

# Part V — Practical oral-exam readiness

## 26. Questions an examiner may ask while you are demonstrating commands

### Q416. Before writing a query, what should you verify?
**Answer:** Verify the current database, collection name, document structure, actual field names, data types, and sample records. Then write the filter and test it with `find()` before using it in an update or delete operation.

### Q417. Why should you run `find()` before `updateMany()` or `deleteMany()`?
**Answer:** It confirms which documents the filter will affect. This reduces the risk of changing or deleting unintended records.

### Q418. What is the safest way to demonstrate a destructive operation in a lab?
**Answer:** Use a small test dataset, inspect the filter first, show the matched documents, execute the operation, and verify the result. Do not run an empty filter unless the task explicitly requires deleting all records.

### Q419. What do you do if you do not remember the exact syntax?
**Answer:** State the operation and its logic clearly, use the shell's available help where possible, and build the command from the method signature. For example: collection method, filter, update document, and options. Do not guess at a destructive command.

### Q420. How do you show that an insertion succeeded?
**Answer:** Check the insertion result for `acknowledged` and the inserted ID, then query the record with `findOne()` using a unique key.

### Q421. How do you prove that an update succeeded?
**Answer:** Check `matchedCount` and `modifiedCount`, then retrieve the document and verify the changed field.

### Q422. How do you prove that a delete succeeded?
**Answer:** Check `deletedCount` and query again to confirm the record is absent.

### Q423. How do you explain a pipeline to the examiner?
**Answer:** Describe the input collection, then explain every stage in order: what it filters, transforms, groups, joins, sorts, or limits. Finally explain what one output document represents.

### Q424. How do you explain an index to the examiner?
**Answer:** State the query pattern it supports, show the index definition, run the query with `explain("executionStats")`, and discuss the change in scan stage and examined-document or examined-key counts.

### Q425. How do you explain a schema design decision?
**Answer:** Identify the entity, its relationship and expected growth, explain the common read/write patterns, and then justify embedding or referencing. Mention atomicity, duplication, document size, and query cost where relevant.

### Q426. How do you explain the difference between a design that works and one that scales?
**Answer:** A working design returns correct results for sample data. A scalable design also handles expected data volume, concurrency, growth, query frequency, indexes, and failure scenarios with acceptable performance and operational cost.

### Q427. How do you explain why a feature cannot run on your local standalone server?
**Answer:** Identify the deployment prerequisite. For example, multi-document transactions and change streams require a replica set or sharded cluster. Explain that the limitation is topology-related, not a syntax error.

### Q428. If your case-study scenario changes from hospital to library, what remains the same?
**Answer:** The MongoDB operations remain the same: create collections, model documents, CRUD, filters, arrays, indexes, aggregation, validation, and deployment concepts. Only collection names, fields, business rules, and query conditions change.

### Q429. What is the best way to handle a case-study question with unfamiliar entities?
**Answer:** Extract entities and relationships, map each required operation to a collection and field, choose embedding or references according to access patterns, define data types, insert representative records, then implement CRUD, query, aggregation, and advanced requirements in order.

### Q430. What should you say when the case study does not specify a field required by your query?
**Answer:** State the assumption explicitly and either add the field to the proposed schema or derive it through a join. Do not pretend the field exists in the supplied sample document when it does not.

---

## 25. Additional installation, authentication, and operations follow-ups

### Q431. Does `mongosh` start the MongoDB server?
**Answer:** No. `mongosh` is a client. The `mongod` server process must already be running and reachable. On a computer where MongoDB is installed as a Windows service, the service can be started independently of the shell.

### Q432. How can MongoDB be started on Windows?
**Answer:** If the installer registered MongoDB as a Windows service, an administrator can start it with `net start MongoDB` or through the Services application. If it was not installed as a service, run `mongod` with a valid configuration file or data path. The exact service name and configuration path depend on installation.

### Q433. What does `mongod --dbpath` do?
**Answer:** It starts the server using the specified directory for database files, for example `mongod --dbpath "C:\\data\\db"`. The directory must exist and the server process must have permission to write to it. Do not start a second server using a data path already in use by another process.

### Q434. Which settings are commonly found in `mongod.cfg`?
**Answer:** Common settings include `storage.dbPath`, `systemLog.path`, `net.port`, `net.bindIp`, `security.authorization`, and `replication.replSetName`. Not every installation uses the same file path or settings.

### Q435. How do you connect to a local MongoDB server?
**Answer:** A common local command is `mongosh "mongodb://127.0.0.1:27017"`. If authentication is enabled, supply credentials securely and specify the authentication database when necessary.

### Q436. What is a MongoDB connection URI?
**Answer:** A URI commonly begins with `mongodb://` for a standard connection or `mongodb+srv://` for a DNS seed-list connection. It can identify hosts, ports, options, and authentication information. Avoid exposing a URI containing credentials in screenshots, source code, or logs.

### Q437. What does `authSource` mean in a connection URI?
**Answer:** `authSource` identifies the database where the user's credentials are stored. A user created in the `admin` database generally authenticates against `admin`, even when the application connects to `HospitalDB`.

### Q438. What are the `admin`, `local`, and `config` databases?
**Answer:** `admin` is used for administrative operations and commonly stores administrator users. `local` stores instance-specific data such as replica-set state and the oplog and is not replicated like ordinary application data. `config` stores metadata used by sharded clusters.

### Q439. How do you check whether the server is reachable?
**Answer:** From `mongosh`, run `db.runCommand({ping:1})`. A successful response indicates that the connected server responded to the ping command; it does not prove that every application permission or collection operation will succeed.

### Q440. Why might `show dbs` not display a database after `use HospitalDB`?
**Answer:** Selecting a database name does not necessarily create stored database data. The database generally appears after a write or collection creation has persisted data. Also verify that the connected user has permission to list databases.

### Q441. How do you delete the current database?
**Answer:** Use `db.dropDatabase()` after selecting the intended database. It is destructive and removes the database's collections and data. Always verify the current database with `db` first.

### Q442. How do you create a MongoDB user?
**Answer:** Select the database where the user should be defined, then use `db.createUser({user:"appUser",pwd:"use-a-strong-secret",roles:[{role:"readWrite",db:"HospitalDB"}]})`. Use a strong password and do not reuse example lab credentials in production.

### Q443. Why might you create the first administrator in the `admin` database?
**Answer:** The `admin` database is the administrative authentication database for deployment-wide administrative users and roles. The exact initial-user procedure depends on whether access control is enabled and whether users already exist.

### Q444. Does creating a user automatically enable authentication?
**Answer:** No. Creating a user and enabling access control are separate configuration steps in a self-managed deployment. After configuring authorization, restart or reload the server as required by the installation procedure and reconnect with appropriate credentials.

### Q445. What happens if authentication is enabled but you connect without credentials?
**Answer:** The server may allow a connection but deny database operations that require authentication. The client must authenticate as a user with the necessary role on the appropriate authentication database.

### Q446. What is journaling?
**Answer:** Journaling records changes in a journal so MongoDB can recover to a consistent state after certain unexpected shutdowns. It supports crash recovery; it does not replace backups or protect against every form of data loss.

### Q447. What is the difference between `mongostat` and `mongotop`?
**Answer:** `mongostat` provides a quick view of server activity and operational counters. `mongotop` shows time spent reading and writing data by collection. They are command-line monitoring utilities and may need separate installation through MongoDB Database Tools.

### Q448. What is a chunk in a sharded cluster?
**Answer:** A chunk is a range or partition of shard-key values assigned to a shard in a range-based sharded collection. MongoDB uses chunk metadata and balancing mechanisms to distribute data across shards.

### Q449. What is the balancer in a sharded cluster?
**Answer:** The balancer is the cluster process that helps maintain an appropriate distribution of chunks across shards by moving data when needed. Balancing is an operational activity and can consume network and disk resources.

### Q450. What is zone sharding?
**Answer:** Zone sharding associates ranges of shard-key values with named zones and maps zones to selected shards. It can help keep certain data ranges on specific shards, for example for geographic or regulatory placement requirements, when the shard-key design supports it.

### Q451. Why are config servers deployed as a replica set?
**Answer:** Sharded-cluster metadata is critical for routing and management. A config server replica set provides redundancy and availability for that metadata rather than relying on one config-server process.

### Q452. What does `shardCollection` do?
**Answer:** It enables sharding for a specified collection using a chosen shard key, after the cluster is configured for sharding and the relevant prerequisites are met. It does not create a complete sharded cluster by itself.

### Q453. What is schema versioning?
**Answer:** Schema versioning is a way to identify which version of a document's structure it follows, often by storing a field such as `schemaVersion`. It helps applications handle gradual migrations when document shapes evolve.

### Q454. Why is single-document atomicity important in MongoDB?
**Answer:** It allows several field and array changes within one document to succeed or fail as one atomic write. A data model that keeps a business invariant within one document can often avoid the cost and complexity of a multi-document transaction.

### Q455. What is the difference between `w:1` and `w:"majority"`?
**Answer:** `w:1` requests acknowledgment from the primary. `w:"majority"` requests acknowledgment according to the replica set's majority write-concern rules. The stronger acknowledgment can improve durability guarantees but may increase latency.

### Q456. What is a change-stream resume token?
**Answer:** It is a token included with a change event that allows a consumer to resume watching from a known point, provided the required oplog history is still available and the stream is resumed correctly.

### Q457. Why should a change-stream consumer be idempotent?
**Answer:** A consumer may retry or resume and encounter an event again depending on its checkpointing and processing workflow. Idempotent handling prevents duplicate notifications or duplicate downstream actions.

### Q458. Why should database upgrades be planned?
**Answer:** Upgrades can affect compatibility, driver behavior, feature availability, and operational procedures. Test the target version with application code and backup/restore procedures, review release notes, and plan maintenance and rollback options.

### Q459. Is a successful backup command enough to prove disaster recovery works?
**Answer:** No. You must test restoration, verify data and indexes, validate application connectivity, and measure how long recovery takes. A backup that cannot be restored is not a reliable recovery plan.

### Q460. What should you do before changing a production schema or index?
**Answer:** Understand the affected queries and writes, test the change on representative data, measure impact, plan for compatibility and rollback, and schedule the change to limit operational risk. Avoid destructive schema changes without a verified backup and migration plan.

---

# Part VI — Final revision and answer strategy

## 27. High-priority questions to master first

If revision time is limited, master these topics in order. They cover the most reusable concepts across case studies:

1. MongoDB vs relational databases; database, collection, document, BSON.
2. `mongod` vs `mongosh`; database selection and collection creation.
3. `insertOne`, `insertMany`, `find`, `findOne`, `updateOne`, `updateMany`, `deleteOne`, `deleteMany`.
4. `$gt`, `$gte`, `$lt`, `$lte`, `$in`, `$nin`, `$and`, `$or`, `$not`, `$exists`, `$regex`.
5. Arrays: direct match, `$all`, `$elemMatch`, `$size`, `$push`, `$addToSet`, `$pull`.
6. Projection, sort, limit, skip, and cursor basics.
7. Embedding vs referencing; bounded vs unbounded arrays; schema validation.
8. Index types, compound-index order, unique indexes, multikey indexes, covered queries.
9. Aggregation: `$match`, `$project`, `$group`, `$sum`, `$avg`, `$unwind`, `$lookup`, `$sort`, `$limit`.
10. `$text` and text indexes.
11. Transactions and ACID; single-document atomicity vs multi-document transactions.
12. Replica sets: primary, secondary, oplog, election, failover, replication lag.
13. Sharding: shard key, shard, `mongos`, config servers, targeted queries, scatter-gather.
14. `explain("executionStats")`, `COLLSCAN`, `IXSCAN`, `totalDocsExamined`.
15. Backup vs replication; `mongodump`, `mongorestore`.
16. Authentication vs authorization; roles and least privilege.
17. Change streams and their deployment prerequisite.
18. HospitalDB design decisions and the six aggregation reports.

## 28. A strong 30-second explanation template

When asked to explain an implementation, use this order:

**Purpose:** “This operation is required to …”  
**Data:** “The relevant collection is … and the important fields are …”  
**Method:** “I use … because …”  
**Correctness:** “The filter/relationship/validation ensures …”  
**Performance:** “The relevant index or pipeline optimization is …”  
**Verification:** “I verify the result using …”

Example — appointment lookup:

> “The purpose is to retrieve a doctor's appointments within a date range. The data is in the `appointments` collection, using `doctor_id` and `appointment_date`. I filter by the doctor ID and a half-open date interval. A compound index on `{doctor_id: 1, appointment_date: 1}` supports that access pattern. I verify the returned records and inspect `explain("executionStats")` to see whether MongoDB uses an index scan.”

## 29. Common viva mistakes to avoid

- Saying MongoDB is completely schema-less. Say schema-flexible; validation can enforce rules.
- Saying BSON and JSON are identical. BSON is binary and has additional types.
- Saying a collection is exactly the same as a relational table. It is a useful analogy, not an exact equivalence.
- Saying all data should be embedded. Unbounded or independently managed data often belongs in a separate collection.
- Saying every reference is a foreign key. MongoDB does not automatically enforce relational foreign keys.
- Saying an index always makes a query faster. Indexes have read, write, memory, and storage trade-offs.
- Saying `IXSCAN` is always better than `COLLSCAN`. The winning plan depends on selectivity, collection size, and result size.
- Counting after `$unwind` without knowing that the pipeline now represents array elements.
- Forgetting that `$lookup` produces an array.
- Grouping monthly data only by month number and accidentally combining different years.
- Summing billed amount when the task asks for collected revenue.
- Saying a replica set is a backup. It is not.
- Saying sharding is the same as replication. Sharding partitions data; replication copies data.
- Claiming multi-document transactions or change streams work on a standalone server.
- Assuming the MongoDB login credentials are the same on every machine.
- Running `updateMany({})`, `deleteMany({})`, or `drop()` without checking the target.

## 30. Quick comparison table

| Comparison | Correct distinction |
|---|---|
| MongoDB vs SQL | Document/collection model vs relational table model; compare by workload, not slogans. |
| JSON vs BSON | Text interchange format vs binary document representation with additional types. |
| `mongod` vs `mongosh` | Database server process vs interactive shell client. |
| `find()` vs `aggregate()` | Retrieve matching documents vs multi-stage transformation and analytics. |
| `$set` vs `replaceOne()` | Modify selected fields vs replace the document contents. |
| `$push` vs `$addToSet` | Append including duplicates vs add only if not already present. |
| Embedding vs referencing | Store related data together vs store separately and link by identifiers. |
| Single-field vs compound index | Index one field vs multiple fields in a defined order. |
| Unique vs ordinary index | Enforces key uniqueness vs accelerates access without uniqueness guarantee. |
| `COLLSCAN` vs `IXSCAN` | Scan collection documents vs scan index keys. |
| `$group` vs `$project` | Combine documents into groups vs reshape documents individually. |
| `$lookup` vs `$unwind` | Join another collection into an array vs expand an array into pipeline rows. |
| Transaction vs backup | Atomic logical unit of work vs recoverable copy of data. |
| Replication vs sharding | Redundant copies for availability vs partitioning for scale. |
| Authentication vs authorization | Verify identity vs determine permissions. |
| `mongodump` vs `mongoexport` | Backup/restore dump format vs JSON/CSV data interchange. |

## 31. Official documentation references for study before going offline

These official MongoDB references are useful for checking behavior against the server version installed in your lab. Save this Markdown file locally before the exam; the links themselves require internet access.

- MongoDB Manual: https://www.mongodb.com/docs/manual/
- Documents and BSON: https://www.mongodb.com/docs/manual/core/document/
- Data modeling: https://www.mongodb.com/docs/manual/data-modeling/
- CRUD operations: https://www.mongodb.com/docs/manual/crud/
- Query documents: https://www.mongodb.com/docs/manual/tutorial/query-documents/
- Query and projection operators: https://www.mongodb.com/docs/manual/reference/operator/query/
- Indexes: https://www.mongodb.com/docs/manual/indexes/
- Aggregation pipeline: https://www.mongodb.com/docs/manual/aggregation/
- Transactions: https://www.mongodb.com/docs/manual/core/transactions/
- Replication: https://www.mongodb.com/docs/manual/replication/
- Sharding: https://www.mongodb.com/docs/manual/sharding/
- Change streams: https://www.mongodb.com/docs/manual/changeStreams/
- Schema validation: https://www.mongodb.com/docs/manual/core/schema-validation/
- Security: https://www.mongodb.com/docs/manual/security/
- Monitoring: https://www.mongodb.com/docs/manual/administration/monitoring/
- Database Tools: https://www.mongodb.com/docs/database-tools/

---

**End of viva bank.** Practise answering aloud in your own words. A strong viva answer explains not only *what* a command does, but also *why* that data model or operation is appropriate, what assumptions it relies on, and how you would verify the result.
