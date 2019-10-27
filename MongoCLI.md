### Setup Info
* Install Mongo on Windows Box
* Set environment path to the binary folder of Mongo DB
* The connection string is found at : Mongo Atlas
1. Login: Password - "the short spicy one"
2. Select Cluster
3. [CONNECTIONS] button
4. "Connect with Mongo Shell"
5. Copy connection string
6. Paste and run from windows box
7. Enter password: "short and spicy one"
### Frequently used commands:
* [Top 10 mongodb commands](https://dzone.com/articles/top-10-most-common-commands-for-beginners)
1. Login string: mongo "mongodb+srv://cluster0-vgrym.mongodb.net/test"  --username alanchu
2. show dbs
3. use databaseName
4. authenticate and logout
```
// Authenticate
db.auth("username", "password");
// Logout
db.logout()
```
5. List collections
```
// List down collections of the current database
show collections;
db.getCollectionNames();
// List down all the users of current database
show users;
db.getUsers();
// List down all the roles
show roles
```
6. db.createCollection("collectionName"); 
7. Insert a document
```
// Insert single document
db.<collectionName>.insert({field1: "value", field2: "value"})
// Insert multiple documents
db.<collectionName>.insert([{field1: "value1"}, {field1: "value2"}])
db.<collectionName>.insertMany([{field1: "value1"}, {field1: "value2"}])
```
8.  Save a document
```
db.<collectionName>.save({"_id": new ObjectId("jhgsdjhgdsf"), field1: "value", field2: "value"});
```
9. Display records
```
// Retrieve all records
db.<collectionName>.find();
// Retrieve limited number of records; Following command will print 10 results;
db.<collectionName>.find().limit(10);
// Retrieve records by id
db.<collectionName>.find({"_id": ObjectId("someid")});
//
// Retrieve values of specific collection attributes by passing an object having 
// attribute names assigned to 1 or 0 based on whether that attribute value needs 
// to be included in the output or not, respectively.
db.<collectionName>.find({"_id": ObjectId("someid")}, {field1: 1, field2: 1});
db.<collectionName>.find({"_id": ObjectId("someid")}, {field1: 0}); // Exclude field1
// Collection count
db.<collectionName>.count();
```
10. Admins commands
```
//
// Get the collection statistics 
//
db.<collectionName>.stats()
db.printCollectionStats()
//
// Latency statistics for read, writes operations including average time taken for reads, writes
// and related umber of operations performed
//
db.<collectionName>.latencyStats()
//
// Get collection size for data and indexes
//
db.<collectionName>.dataSize() // Size of the collection
db.<collectionName>.storageSize() // Total size of document stored in the collection
db.<collectionName>.totalSize() // Total size in bytes for both collection data and indexes
db.<collectionName>.totalIndexSize() // Total size of all indexes in the collection
``` 
 