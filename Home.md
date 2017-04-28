Welcome to the mongodb_compression wiki!

[MongoDB – WiredTiger Storage Engine](http://www.treselle.com/wp-content/uploads/freshizer/336afea6a9158757126109749d9c724d_mongoDB_compression-863-430-c.jpg)

Storage engine is an integral part of the MongoDB database as it defines the way relational and non-relational data is stored in the disk.The types of storage engines in MongoDB are:

**In-memory**

*     Persists all data in memory.
*     Good for testing purpose as all data will be erased on stopping MongoDB.

**MMAPv1 (default until v3.0)**

*     MongoDB’s original storage engine based on memory mapped files.
*     Excels at workloads with high volume inserts, reads, and in-place updates.

**WiredTiger (default from v3.2)**

*     Uses document-level concurrency control for write operations
*     Allows modification of different documents of a collection by multiple clients at the same time.
*     Provides three compression options for collections:
        zlib – lower performance and higher compression than Snappy
        Snappy – higher performance and lower compression than zlib

One of the most compelling features of the WiredTiger storage engine is compression.In this blog, we will discuss about different compression techniques used in MongoDB-v3.x.

Visit our blogs for more details,

[MongoDB – WiredTiger Storage Engine](http://www.treselle.com/blog/mongodb-wiredtiger-storage-engine/)

[MongoDB Shard – Part I](http://www.treselle.com/blog/mongodb-shard-part-i/)

[MongoDB Shard Setup – Part II](http://www.treselle.com/blog/mongodb-shard-setup-part-ii/)