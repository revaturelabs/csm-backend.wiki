# This files handles database connection for the program 

# SingletonMeta
''' This will enforce the singleton design pattern on the DatabaseConnection class '''\
We want one instance of the database connection. Multiple threads will all share the same connection. We want a single database object so changes made are consistent across connections. Our setup followed much of this example:\
https://refactoring.guru/design-patterns/singleton/python/example#example-0

### call(cls, *args, **kwargs)
''' This function will ensure that every initialized object of a class refers to the same instance of the class '''\
Possible changes to the value of the `__init__` argument do not affect the returned instance.

# DatabaseConnection(metaclass=SingletonMeta)
''' This is the singleton object that handles all database connection and collection references '''

### __init__
''' This is the constructor. It connects to the database then creates references to the collections that it should have '''\
The constructor for the DatabaseConnection includes the Mongo URI that is sent into pymongo.MongoClient along with the database name, _db, and the collections of _swots, _associates, and _managers

Each of these variables are intended for internal use and as such are prefixed with the '_' before the variable name.
### get_swot_collection
''' This is a getter for the swot collection '''\
Gets called in instantiate_db.py

### get_associates_collection
''' This is a getter for the associates collection '''\
Gets called in instantiate_db.py

### get_managers_collection
''' This is a getter for the managers collection '''\
Gets called in instantiate_db.py


