## SWOT database 

### create_swot(query_key, query_val, new_swot)
''' Creates a SWOT for am associate in the database. Query Key should be either
    salesforce_id or email '''\
This method takes in a query_key and a query_value, each as strings, and a new_swot as a dictionary. This method verifies that all the keys of the incoming swot dict are in the list of the required fields, which is defined in this method as:\
required_fields = ['Strengths, 'Weaknesses', 'Opportunities', 'Threats', 'Notes', 'date_created', 'author']

Next, if all the required fields are present, a try-except block is entered. In the try, the swot is assigned an id and sent into update_associate_swot where it is added to the corresponding associate object. It is then made into a dictionary and the newly created SWOT is returned.\
Gets called in the post method of the EmployeeIdRoute class in employees.py

### _get_id()
'''Retrieves the next id in the database and increments it'''\
Returns a count to assign as an id when called.\
Gets called in the create_swot method in swot_db.py.
