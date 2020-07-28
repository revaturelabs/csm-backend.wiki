# Database Modules

## Associates

### _associates = DatabaseConnection().get_associates_collection()
'''This is used as a singleton object that handles database connection and collection references '''

### def create_associate(new_associate: Associate)
'''Creates a new associate in the database'''

This function is used to create a new associate and adding them to the database. This function can be used to add any associate from the batch.\
Gets called in create_associate_from_scheduler().

### def create_associates_from_scheduler()
''' Calls the processing function to get a list of associates being promoted '''

This function calls that batch_current function which then in turn grabs all the associates in that batch that have graduated. From there it calls the create_associate function to insert the employees in the database. If the associate cannot be added, a log will display what associate was not able to be processed.\
Gets called in app.py in the scheduler.add.job after the scheduler is initialized. The newly promoted batches are pulled on a weekly basis, and the associates are saved into the MongoDB.

### def read_all_associates()
'''Returns all associates'''

This function is used to read all associates from the database.

### def read_all_associates_by_query(query_dict)
'''Takes in a query_dict and returns a list of info based on that query'''

This function will take any query dict that will filter and return associates that adhere to those specifications. A example would be querying by there ID's.

### def read_one_associate_by_query(query_dict)
'''Takes in an associate query dict and returns one associate matching query'''

This function will take any query dict that will filter and return an associate that adhere to those specifications. A example would be querying by there ID's. 

### def update_associate_swot(query_dict, swot_id)
'''Takes in a associate query_dict, a swot_id, and appends the swot_id to the matching 
    associate's swot field in the database. If there are no swots in the field (i.e. the field is
    null in the database), it creates an array with the swot_id inside instead.'''

This function will help facilitate updating the associates swot field in the database even if the associate is not assigned a swot, an empty array will be assigned accordingly.

### def get_associate_batch_id(query_dict)
'''Takes in a query dict of the associate's email and returns the batch_id'''

This function is used to take in a query dict of a individual associates email and return his or her batch ID that will be for identification reasons.

### def _get_id()
'''Retrieves the next id in the database and increments it'''

This function is used to retrieve the next unique ID in the database and assign it accordingly.

### def get_associate_sf_id(email)
'''Takes in a query dict of the associate's email and returns the salesforce id'''

This function is used to take in an associates email address as a query dict and will return there assigned salesforce ID.