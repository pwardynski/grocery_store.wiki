DATABASE:

**use DATABASE_NAME** - Basic syntax of use DATABASE statement

**db** - To check your currently selected database

**show dbs** - If you want to check your databases list

**db.movie.insert({"name":"tutorials point"})** - example of insert a document into db

**db.dropDatabase()** - to delete a db


COLLECTIONS:

**db.createCollection("mycollection")** - To create collection

**show collections** - to show the list of collections

**db.createCollection("mycol", { capped : true, autoIndexId : true, size : 6142800, max : 10000 } )** - to create collection with example options 

**In MongoDB, you don't need to create collection. MongoDB creates collection automatically, when you insert some document.**

**db.COLLECTION_NAME.drop()** - to drop collection


INSERT/SAVE

**db.COLLECTION_NAME.insert(document)**
**db.COLLECTION_NAME.save(document)** - to insert data into MongoDB collection

QUERY

**db.COLLECTION_NAME.find()** - To query data from MongoDB collection

**db.mycol.find().pretty()** - To query data from MongoDB collection in formated way

**db.mycol.find({$and:[{"field_name":"field_value"},{"field_name": "field_value"}]}).pretty()** - to query with AND

**db.mycol.find({$or:[{"field_name":"field_value"},{"field_name": "field_value"}]}).pretty()** - to query with OR

**db.mycol.find({"likes": {$gt:10}, $or: [{"by": "tutorials point"}, {"title": "MongoDB Overview"}]}).pretty()** - To query 'where likes>10 AND (by = 'tutorials point' OR title = 'MongoDB Overview')'

UPDATE/SAVE

**db.COLLECTION_NAME.update(SELECTION_CRITERIA, UPDATED_DATA)** - to update the document, for example:
**db.mycol.update({'title':'mdb'},{$set:{'title':'ndb'}})**

**db.mycol.update({'title':'mdb'},{$set:{'title':'ndb'}},{multi:true})** - to update multiple documents

**db.COLLECTION_NAME.save({_id:ObjectId(),NEW_DATA})** - To replace the existing document with the new document

DELETE

**db.COLLECTION_NAME.remove(DELLETION_CRITTERIA)** - to delete a document from the collection, for example:
**db.mycol.remove({'title':'MongoDB Overview'})**

PROJECTION

**db.COLLECTION_NAME.find({},{KEY:1})** - to project only key values from collecrion, for example **db.mycol.find({},{"title":1,_id:0})**

LIMIT

**db.COLLECTION_NAME.find().limit(NUMBER)** - to display only limited number of documents in collection, for example: **db.mycol.find({},{"title":1,_id:0}).limit(2)**

SKIP

**db.COLLECTION_NAME.find().limit(NUMBER).skip(NUMBER)** - to skup a number of displayed documents using limit, for example: **db.mycol.find({},{"title":1,_id:0}).limit(1).skip(1)**

SORT

**db.COLLECTION_NAME.find().sort({KEY:1})** - to display key value from documents in order. Using 1 - ascending, using -1 - descending  order. For example: **db.mycol.find({},{"title":1,_id:0}).sort({"title":-1})**


