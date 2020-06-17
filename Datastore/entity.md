# Overview

Each entity in a Datastore mode database has a key that uniquely identifies it. 

The key consists of the following components:

1.  The namespace of the entity, which allows for multitenancy
2.  The kind of the entity, which categorizes it for the purpose of queries
3.  An identifier for the individual entity, which can be either:
    a key name string
    OR
    an integer numeric ID
4.  An optional ancestor path locating the entity within the database hierarchy


# Kind

Each entity is of a particular kind, which categorizes the entity for the purpose of queries: 

For instance, a task list application might represent each task to complete with an entity of kind Task.

All kind names that begin with two underscores (__) are reserved and may not be used.

# Identifiers

In addition to a kind, each entity has an identifier, assigned when the entity is created. 

Because it is part of the entity's key, the identifier is associated permanently with the entity and cannot be changed. 
It can be assigned in either of two ways:

1.  Your application can specify its own key name string for the entity.
OR
2.  You can have Firestore in Datastore mode automatically assign the entity an integer numeric ID.

The following example creates a key with kind Task using a key name, "sampleTask", as the identifier:

key = client.key('Task', 'sample_task')

Datastore mode can also automatically assign IDs. 
Datastore mode generates a random sequence of unused IDs that are approximately uniformly distributed. 
Each ID can be up to 16 decimal digits long.

key = client.key('Task')
Important: Don't use the value 0 (zero) for the ID. If you do, you will get an automatically allocated ID.


# Ancestor / Hierarchy

Entities in a Datastore mode database form a hierarchically structured space similar to the directory structure of a file system. 
When you create an entity, you can optionally designate another entity as its parent; 
the new entity is a child of the parent entity (note that unlike in a file system, the parent entity need not actually exist). 
An entity without a parent is a root entity. 
The association between an entity and its parent is permanent, and cannot be changed once the entity is created. 
Datastore mode will never assign the same numeric ID to two entities with the same parent, or to two root entities (those without a parent).

An entity's parent, parent's parent, and so on recursively, are its ancestors; 
its children, children's children, and so on, are its descendants. 

The sequence of entities beginning with a root entity and proceeding from parent to child, leading to a given entity, constitute that entity's ancestor path. 
The complete key identifying the entity consists of a sequence of kind-identifier pairs specifying its ancestor path and terminating with those of the entity itself:

[User:alice, TaskList:default, Task:sampleTask]

[User:alice]


key = client.key('TaskList', 'default', 'Task', 'sample_task')
# Alternatively
parent_key = client.key('TaskList', 'default')
key = client.key('Task', 'sample_task', parent=parent_key)

TaskList
├───default
│   └───Task
│       ├───sample_task
│       ├───sample_task2


ZX: A minimal level should be like:

<app_name>
├───<type_collection_name>
│   └───<owner>
│       ├───<type>
│       │   └───<record-of-type>
│       │   └───<record-of-type>

It should be 4 levels at least if we want to perform cross type transactions.



<type_collection_name>
├───<owner>
│   └───<type>
│       ├───<record-of-type>
│       ├───<record-of-type>

Messages
├───zhixian
│   └───Message
│       ├───message1
│       ├───message2





# Entity groups

An entity group consists of a root entity and all of its descendants. 
Applications typically use entity groups to organize highly related data. 
For example, an application could use an entity group to store data about one product, or one user profile.

System-allocated ID values are guaranteed unique to the entity group. 
If you copy an entity from one entity group or namespace to another and wish to preserve the ID part of the key, be sure to allocate the ID first to prevent Datastore from selecting that ID for a future assignment.


C:.
├───code
│   └───public-web
│       ├───api
│       │   └───__pycache__
│       ├───dev
│       │   └───mod
│       ├───helpers
│       │   └───__pycache__
│       ├───modules
│       │   └───__pycache__
│       ├───pages
│       │   └───__pycache__
│       ├───views
│       │   ├───site
│       │   ├───_layouts
│       │   └───_macros
│       └───wwwroot
│           ├───.well-known
│           │   └───acme-challenge
│           ├───css
│           ├───fonts
│           ├───images
│           └───scripts
└───wiki
    └───Datastore