MONGODB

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
