# Models

## SWOT
### __init__
'''{datetime created, category, notes}'''
Constructor containing strengths weaknesses, opportunities, threats, notes, and the creation date. Contains these because each piece

### add_swot_item
'''Adding item to swot content'''
We put in an add swot to allow 

swot_type refers to strengths, weaknesses
content = string that is appended to the swot_type
Takes in a swot_type, checks if swot_type is in self.dict and appends the content to add to the swot.

### to_dict
''' Return a dict with a stringified date '''
Takes in a swot object and returns a swot_dict
This is here because 

### from_dict
'''Creates a SWOT instance from a dict'''
Takes in an input_dict and returns a swot object
This is here to 


