## SWOT database 

### create_swot(query_key, query_val, new_swot)
''' Creates a SWOT for am associate in the database. Query Key should be either
    salesforce_id or email '''\
This method takes in a query_key and a query_value, each as strings, and a new_swot as a dictionary. For removing the issue of case sensitivity regarding the keys of the swot, this method first uses the lower() built-in method to make all incoming keys lowercase. Next, this method verifies that all the keys of the incoming swot dict are in the list of the required fields, which is defined in this method as:\
required_fields = ['strengths, 'weaknesses', 'opportunities', 'threats', 'notes']

Next, if all the required fields are present, a try-except block is entered. In the try, the swot is assigned an id and sent into update_associate_swot where it is added to the corresponding associate object. It is then made into a dictionary and the newly created SWOT is returned.

### read_swot_by_id(swot_id)
'''This function will be for retrieving a swot from the database'''\
Returns a particular SWOT based on the id sent in.\
Gets called in EmployeeIdRoute in employees.py

### _get_id()
'''Retrieves the next id in the database and increments it'''\
Returns a count to assign as an id when called.\
Gets called in the create_swot method in swot_db.py.
