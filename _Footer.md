With WiredTiger integration, MongoDB has gone to another higher level by:

*     Reducing storage issues.
*     Providing higher compression.
*     Reducing impact on query performance with options like creating index & few configuration params (directoryPerDB, directoryForIndexes, cacheSizeGB).

**Note:** _The more aggressive the compression, the longer it takes to decompress the data for reads/updates._