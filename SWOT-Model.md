## SWOT
### __init__
'''Constructor for SWOT'''

Constructor containing Strengths, Weaknesses, Opportunities, Threats, each as array, Notes as a string, and the creation date. These each start with upper case letters to match Front end styling as they are printed out in the front end. 

### to_dict(self)
''' Return a dict with a stringified date '''

This transforms the SWOT to a dictionary when called. It stringifies date for front-end to make it parsible. More front-end friendly.
Gets called in swot_db in the create_swot method.

### from_dict(cls, input_swot)
'''Creates a SWOT instance from a dict'''

This transforms the SWOT from a dictionary to an object. 

Gets called in swot_db in the create_swot method.


