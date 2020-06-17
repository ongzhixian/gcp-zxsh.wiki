# Overview
The data values associated with an entity consist of one or more properties. 
Each property has a name and one or more values.

A property with more than one value is called an array property.

Types:
                field name:     type:
1.  Array       arrayValue      ArrayValue
2.  Boolean     booleanValue    true or false
3.  Blob        blobValue       string. Must be base64-encoded.
4.  DateTime    timestampValue  string (RFC 3339 formatted, with milliseconds, for instance 2013-05-14T00:01:00.234Z)
5.  Embedded    entityValue     a JSON entity
6.  Float       doubleValue     number
7.  Geographic  geoPointValue   JSON latitude/longitude pair
8.  Integer     integerValue    number or string. Use strings for integers that cannot be exactly represented as numbers.
9.  Key         keyValue        JSON Datastore mode key
10. Null        nullValue       null
11. Text        stringValue     string


# Examples

task = datastore.Entity(
    key,
    exclude_from_indexes=['description'])

task.update({
    'category': 'Personal',
    'description': 'Learn Cloud Datastore',
    'created': datetime.datetime.utcnow(),
    'done': False,
    'priority': 4,
    'percent_complete': 10.5,
})

task.update({
    'tags': [
        'fun',
        'programming'
    ],
    'collaborators': [
        'alice',
        'bob'
    ]
})