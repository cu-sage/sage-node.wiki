This page uses [JSON Schema](http://json-schema.org/) to the list the database schemas for all objects stored in MongoDB. Click [here](https://github.com/bugventure/jsen/#json-schema) for a list of guides to JSON Schema.

All objects in the database get assigned an [ObjectId](https://mongodb.github.io/node-mongodb-native/api-bson-generated/objectid.html) the first time the object is saved. All properties of the type `ObjectId` refer to another object in the database.

#Assignment Schema
````javascript
{
}
````

#Class Schema
````javascript
{
  name: {
    type: String,
    trim: true
  },
  teacher: {
    type: ObjectId,
    ref: 'Teacher'
  },
  students: [{
    type: ObjectId,
    ref: 'Student'
  }],
  leaderboard: [{
    studentAlias: String,
    score: Number
  }]
}
````

#Student Schema
````javascript
{
  name: {
    type: String,
    trim: true,
    required: true
  },
  avatarUrl: {
    type: String,
    trim: true
  }
}
````

#Teacher Schema
````javascript
{
  name: {
    type: String,
    trim: true,
    required: true
  }
}
````

#Quest Schema
````javascript
{
  assignments: {
    type: ObjectId,
    ref: 'Assignment'
  }
}
````