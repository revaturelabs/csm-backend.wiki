# Database Modules

## Managers

### DB = DatabaseConnection()
'''This is used as a singleton object that handles database connection and collection references'''

### _managers = DB.get_managers_collection()
This is used to reference the managers collection and its data being processed within the src.data.data DatabaseConnection enforcing the guidelines of a singleton database connection structure. The function get_managers_collection is held within the DatabaseConnection class in src.data.data.

### _associates = DB.get_associates_collection()
This is used to reference the associates collection in the mongodb and its data being processed within the src.data.data DatabaseConnection enforcing the guidelines of a singleton database connection structure. The function associates is held within the DatabaseConnection class in src.data.data.

### def manager_login(manager_email)
'''A function that takes in an email and return the corresponding staging manager if one exists'''

This function will serve on login basis for each manager, this function will take a query dictionary of the manager's email and return the individual manager.

### def read_all_managers()
''' This function returns all of the managers '''

This function uses the managers.find({}) MongoDB command to return all the managers from the database.

### def assignment_counter()
''' This will return a list of dicts. The dicts will have an _id field, which will be the
    manager id, and then a 'count' field, which will contain the number of associates that they are
    assigned to. '''

### def update_batches(manager, new_batch)
'''This will take in a manager and a new batch, updating the manager's array of batches with
    the new batch id'''

### def get_all_info()
'''This function gets all info from the managers collection'''

### def get_managers_by_batch(batch_id)
'''This function gets the manager associated with a batch'''
This function will take in a batch ID associated with a manager and return the corresponding manager accordingly.