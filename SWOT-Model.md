## SWOT
### __init__
'''Constructor for SWOT'''

Constructor containing Strengths, Weaknesses, Opportunities, Threats, each as array, Notes as a string, and the creation date. These each start with upper case letters to match Front end styling as they are printed out in the front end. 

### add_swot_item(self, swot_type, content)
'''Adding item to swot content'''

Takes in a swot_type, checks if that key is in the swot dictionary and if so appends the content to the swot.

`.__dict__` is used here instead of .to_dict as the date did not be stringified for parsing. .to_dict would also work here. 
swot_type refers to incoming key and if that key is in the swot dict we can add the content. Keys in the dictionary are: strengths, weaknesses, opportunities, threats, notes. Content is the array of strings that is appended to the swot_type.

Initially, SWOTs were going to be strings sent from the front end instead of the arrays that are now being sent. We ended up using add_swot_item to allow us to instantiate SWOTs in the database as a test. 

Gets called in instantiate_db.py.

### to_dict(self)
''' Return a dict with a stringified date '''

This transforms the SWOT to a dictionary when called. It stringifies date for front-end to make it parsible. More front-end friendly.
Gets called in swot_db in the create_swot method.

### from_dict(cls, input_swot)
'''Creates a SWOT instance from a dict'''

This transforms the SWOT from a dictionary to an object. 

Gets called in swot_db in the create_swot method.


