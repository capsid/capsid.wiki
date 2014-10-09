Commands to set up a sharded database:

Let's assume your database is called `capsidprod`

```javascript
// First let's make some indexes
use capsidprod
db.project.ensureIndex({ "label" : 1 }, {"unique" : true});
db.sample.ensureIndex({ "projectId" : 1, "name" : 1 }, {"unique" : true});
db.alignment.ensureIndex({ "projectId" : 1, "sampleId" : 1, "name" : 1 }, {"unique" : true});
db.genome.ensureIndex({ "pending" : 1 }, {"sparse" : true});
db.feature.ensureIndex({ "genome" : 1, "type" : 1, "start" : 1 });
db.mapped.ensureIndex({ "genome" : 1, "mapsGene" : 1 }, {"sparse" : true});
db.mapped.ensureIndex({ "genome" : 1, "sampleId" : 1, "refStart" : 1 }, {"sparse" : true});
db.mapped.ensureIndex({ "genome" : 1, "projectId" : 1, "refStart" : 1 }, {"sparse" : true});
db.mapped.ensureIndex({ "genome" : 1, "alignmentId" : 1, "refStart" : 1 }, {"sparse" : true});
db.mapped.ensureIndex({ "readId" : 1, "alignmentId" : 1 });
db.user.ensureIndex({ "username" : 1 }, { "unique" : true });
db.role.ensureIndex({ "authority" : 1 }, { "unique" : true });
db.userRole.ensureIndex({ "role" : 1, "user" : 1 }, { "unique" : true });
db.statistics.ensureIndex({ "ownerId" : 1 });
db.fs.chunks.ensureIndex({ "files_id" : 1, "n" : 1 }, { "unique" : true });
db.taxa.ensureIndex({ "parent" : 1 });
db.taxa.ensureIndex({ "left" : 1 });


// CHECK TO SEE IF THERE ARE SHARDS ALREADY
use admin
db.runCommand( { listShards : 1 } );

// ONLY DO THIS IF YOU DON'T HAVE SHARDS SET
sh.addShard( "fervmongo1.res.oicr.on.ca:27018" );
sh.addShard( "fervmongo2.res.oicr.on.ca:27018" );
sh.addShard( "fervmongo3.res.oicr.on.ca:27018" );

// Now enable sharding for your database
sh.enableSharding("capsidprod");
sh.shardCollection("capsidprod.genome", { "gi": 1 } );
sh.shardCollection("capsidprod.feature", { "genome": 1 } );
sh.shardCollection("capsidprod.mapped", { "genome": 1 } );
sh.shardCollection("capsidprod.fs.chunks", { "files_id": 1 } );
sh.shardCollection("capsidprod.statistics", { "gi": 1 } );
```

This won't add the new database to the MongoDB users. You need to do that too. 

```javascript
use capsidprod
db.addUser({user: "capsid", pwd: "<cleartext password>", roles: ["readWrite"]})
```