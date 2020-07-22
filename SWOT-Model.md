# Models

## SWOT
### __init__
'''{datetime created, category, notes}'''

Constructor containing strengths weaknesses, opportunities, threats each as array, notes as a string, and the creation date. Contains these because each piece of the swot.

### add_swot_item(self, swot_type, content)
'''Adding item to swot content'''
Takes in a swot_type, checks if that key is in the swot dictionary and if so appends the content to the swot.

`.__dict__` is used here instead of .to_dict as the date did not be stringified for parsing. .to_dict would also work here. 
swot_type refers to incoming key and if that key is in the swot dict we can add the content. Keys in the dictionary are: strengths, weaknesses, opportunities, threats, notes. Content is the array of strings that is appended to the swot_type.

Initially, SWOTs were going to be strings sent from the front end instead of the arrays that are now being sent. We ended up using add_swot_item to allow us to instantiate SWOTs in the database as a test. 

Gets called in instantiate_db.py.

### to_dict(self)
''' Return a dict with a stringified date '''

Takes in a swot object and returns a swot_dict.

This is here to transform the SWOT to a dictionary when called. It stringifies date for front-end to make it parsible.

### from_dict(cls, input_swot)
'''Creates a SWOT instance from a dict'''

Takes in an input_dict and returns a swot object
This is here to transform the SWOT from a dictionary to an object 


