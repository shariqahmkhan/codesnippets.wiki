Glossary (reference & help ChatGPT)
## Database Basics:<br>
**Document:** A basic unit of data in MongoDB, represented as a JSON-like BSON object, containing field-value pairs.<br>
**Collection:** A group of MongoDB documents, similar to a table in a relational database but with a dynamic schema.<br>
**Database:** A container for collections, holding multiple logically related collections.<br>

## Indexes: <br>
**Index:** A data structure that improves the speed of data retrieval operations on a database.<br>
**Compound Index:** An index that includes multiple fields from the same document to optimize queries involving sorting, filtering, or searching based on multiple fields.<br>
**Multikey Index**: An index that includes fields that hold arrays, allowing efficient querying of array elements.<br>
**Text Index:** A special type of index for full-text search queries on text fields.<br>
**Geospatial Index:** An index for efficient searching based on geographic coordinates.<br>
**Collation:** Specifying language-specific rules for string comparison in queries.<br>
**TTL (Time-to-Live):** Automatically removes documents from a collection after a specified period, based on a timestamp field.<br>
**Sparse Index:** An index that only includes documents that have the indexed field, ignoring documents without the field.<br>
**Unique Index:** Ensures that indexed fields contain unique values, preventing duplicate entries.<br>
**Hashed Index:** A special type of index that uses hashing to improve sharding performance for certain workloads.<br>

## Querying:
**Query:** A command to retrieve data from a collection based on specified criteria, using the find() method.<br>
**Projection:** Selecting specific fields to be returned in the query result using the projection parameter.<br>
**Aggregation Pipeline:** A framework in MongoDB to process data records in a series of stages for complex data processing and transformations.<br>
**Cursor:** A pointer to the result set of a query, allowing iteration over the documents returned.<br>
**Explain Plan:** A query execution plan that shows how MongoDB plans to process a query and use indexes.<br>
**Write Operations:** 19. Insert: Adding a new document or documents to a collection.<br>
**Update:** Modifying existing documents in a collection.<br>
**Delete:** Removing documents from a collection based on specified criteria.<br>
**Write Concern:** The level of acknowledgment required from MongoDB for a write operation to be considered successful.<br>
**Upsert:** A combination of update and insert, which updates a document if it exists or inserts it if it does not.<br>

## Advanced Concepts:
**BSON:** Binary representation of JSON-like documents used to store data in MongoDB.<br>
**Field Promotion:** An optimization in WiredTiger storage engine to promote fields from out-of-line to in-line storage.<br>
**Covered Query:** A query fulfilled using only the index, without accessing the actual documents.<br>
**Index Intersection:** Using multiple single-field indexes to satisfy a compound index query.<br>
**Aggregation Operators:** Various operators used in the aggregation pipeline for data processing.<br>
**Geospatial Queries:** Queries that perform spatial calculations and search based on proximity to geographic coordinates.<br>

## Scalability and Replication:
**Sharding:** Distributing data across multiple servers or shards to achieve horizontal scaling in MongoDB.<br>
**Replica Set:** A group of MongoDB servers maintaining the same data set for high availability.<br>
**Failover:** The automatic process of electing a new primary node in a replica set if the current primary becomes unavailable.<br>

## Other Concepts:
**JSON:** Lightweight data interchange format used to represent data in a human-readable text format.<br>
**FindOne:** A method to retrieve a single document that matches the query criteria.<br>
**Bulk Write:** Executing multiple write operations (inserts, updates, deletes) in a single batch for better performance.<br>
**Change Stream:** Subscribing to real-time changes in a collection, allowing applications to react instantly to database changes.<br>

Distributed vs Sharded: 
A Sharded and distributed deployment allows the database to handle big data, improve performance, and maintain high availability.
Sharding is a means to achieve distribution, but not all distributed deployments necessarily employ sharding. Distributed deployments can utilize other techniques such as replication, where data is replicated across multiple nodes for fault tolerance and availability. Sharding specifically focuses on partitioning data to distribute the workload among multiple nodes.
When a database has both sharded and distributed deployment models, it means that the data is divided into smaller pieces called shards, and these shards are distributed across multiple servers or nodes.

Sharding: The data in the database is split into smaller parts called shards. Each shard contains a portion of the data. <br>
_**Think of it like dividing a large puzzle into smaller pieces.**_ <br>
Distributed: The shards are spread across multiple servers or nodes. Each server holds one or more shards. <br>
_**It's like distributing the puzzle pieces across different people.**_<br>



Differences
SQL vs NoSQL


## Queries vs Aggregation
**Queries** in MongoDB are primarily used to retrieve documents from a collection based on specific criteria. They allow you to specify filtering conditions using query operators, such as $eq, $gt, $lt, and more. With queries, you can retrieve individual documents or a subset of documents that match the specified criteria. Queries are simple and straightforward, focusing on document selection and retrieval. In MongoDB, queries are similar to the "SELECT" statement in SQL.<br>

**Aggregation pipelines** provide a more advanced and flexible way to process and transform data. Aggregation pipelines allow you to perform complex data manipulations and analytics by combining multiple stages of operation
In MongoDB's aggregation pipeline, you can specify multiple stages where each stage represents a step in the data processing. Each stage can perform operations like filtering, grouping, projecting specific fields, sorting, and applying aggregate functions. These stages are similar to SQL's GROUP BY, WHERE, SELECT, and ORDER BY clauses.<br>

_Queries focus on document selection and retrieval, while aggregation pipelines enable complex data processing, transformations, and analytics._


Important Notes:






MongoDB commands
Import suitable libraries
Create a connection
Create a dB (client.db)
Create a collection (db.collection)
Create a document (docu<in JSON format>)
Now insert. Collection.insert_one(docu)


from pymongo import MongoClient

Client = MongoClient("<ConnectionString>")



Troubleshoot

If everything seems ok, check if you are sending same id if so, delete or replace

**Sample Queries**
Movies Released Between Two Years:
db.movies.find({
  year: { $gte: 2018, $lte: 2022 }
})

Movies Directed by Specific Directors:
db.movies.find({
  director: { $in: ["Christopher Nolan", "Steven Spielberg"] }
})

Movies with a Minimum IMDb Rating:
db.movies.find({
  "imdb.rating": { $gte: 8.5 }
})

Movies with Specific Genres and Release Year:
db.movies.find({
  year: 2020,
  genre: { $in: ["Action", "Sci-Fi"] }
})

Movies with a Specific Actor and Genre:
db.movies.find({
  actors: "Tom Hanks",
  genre: "Drama"
})
Movies starting with AB
db.movies.find({
  title: { $regex: "^[AB]", $options: "i" }
})

Index
1. You cannot rename an index once created. Instead, you must drop and re-create the index with a new name.
2. The order of fields listed in a compound index has significance. For instance, if a compound index consists of
{ userid: 1, score: -1 }, the index sorts first by userid and then, within each userid value, sorts by score.
3. MongoDB automatically creates multikey indexes for fields with array values, allowing efficient querying of array elements.

Aggregation

An aggregation pipeline operates on all of the data in a collection. Each stage in the pipeline is applied to the documents passing through, and whatever documents are emitted from one stage are passed as input to the next stage, until there are no more stages left. At this point, the documents emitted from the last stage in the pipeline are returned to the client program, in a similar way to a call to find().
Comment: It’s like multistage filter

MongoDB 5.0 limits the number of aggregation pipeline stages allowed in a single pipeline to 1000.
Each document in the result set is subject to the 16 megabyte 

What can an aggregation solve ?
Get me movies with a title in Ascending order and show only cast names then put them all into an array

$match, $sort, $project, $group, $limit are termed as stage (used for transform, filter, manipulate & process)
$gte, $gt, $lt are operators (used for conditions, comparisons etc)

$set can be used as the results of the pipeline back to MongoDB.

Why aggregation when Python DA (numpy, pandas can do the same thing ?)
The question can be reversed.
MongoDB is database + analysis capability so if you are a web developer with expertise in mongodb, you can still perform Data analysis

Two methods:
Directly write in python and try to perform programmatic error / run
Create it in MongoDB Atlas and then export Python code.



_You can add lookup from another collection_
_Syntax is_<br>
`from {collectionName}`<br>
`localfield {localFieldName}`<br>
`foreignfield {foreignFieldName}`<br>
`as {variableName}`<br>


> **Starting in MongoDB 5.0,[ map-reduce](https://www.mongodb.com/docs/manual/core/map-reduce/) is deprecated:**



**Total Order Quantity**

**sum of price with pizza medium**


`{`
    `"$mediumSizePizza": $match : { size : "Medium" }`
`}`

`{`
    `$group : { "_id" : "$name", totalQuantity: { $sum : "$quantity" } }`
`}`


**Calculate total order value & Average Order Quantity**

`{`
    `$group : {"_id":"$name", totalOrder : {$sum: $mutiply :[$quantity,"$price"]}, AverageOrder : {$avg :"$quantity"}}`

`}`



General comment
1. Syntax

`<operator>: <$key> # when you want to apply operation on key`
`$sum : "$quantity"`

or

`<operator>: {field} # when you want to filter`
`$match : {size:"Medium"}`


2. Use **$** in front of variable to extract its value

3. Operator starts with **$** without any double quotes

4. To store the output of first syntax type use `<variable> : {<operator>:<$key>}`

**Mentioned here in details**: https://www.mongodb.com/docs/manual/meta/aggregation-quick-reference/#std-label-aggregation-expressions


References
1. **Database commands:** https://www.mongodb.com/docs/manual/reference/command/