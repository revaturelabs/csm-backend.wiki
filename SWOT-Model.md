# Models

## SWOT
### __init__
'''{datetime created, category, notes}'''
Constructor containing strengths weaknesses, opportunities, threats, notes, and the creation date. Contains these because each piece

### add_swot_item
'''Adding item to swot content'''
Takes in a swot_type, checks if swot_type is in self.dict and appends the content to the swot.

Initially, we thought SWOTs would be strings sent from the front end instead of the arrays that are now being sent it. We ended up using add_swot_item to allow us to instantiate SWOTs in the database as a test. 

swot_item refers to strengths, weaknesses
content = string that is appended to the swot_type

### to_dict
''' Return a dict with a stringified date '''
Takes in a swot object and returns a swot_dict
This is here because 

### from_dict
'''Creates a SWOT instance from a dict'''
Takes in an input_dict and returns a swot object
This is here to 


