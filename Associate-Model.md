## Associates

### def __init__(self, sf_id='', name='', email='', batch_id='', manager_id='', trainers=None, end_date=datetime.datetime.now())
'''Associate class describing behaviors and attributes of Associates'''

### def get_salesforce_id(self)
''' get_salesforce_id '''\
This method returns the salesforce id of the associate. This is one of the unique identifiers for the associate, the other being an email.
Gets called in create_associates_from_schedule in the associates_db.py file.

### def set_id(self)
'''Sets the _id of the associate'''\
This sets the MongoDB id for the associate. Calls the _get_id in associates_db.py to set the associate's MongoDB id and then set_id is called in the associates_db.py file in create_associate().

## The below methods were built with extensivity in mind. The project will most likely get built out further in the future and we wanted to have these ready for use.

### def get_id(self)
''' Returns the _id of the associate '''

### def get_name(self)
''' Returns the name of the associate '''

### def get_email(self)
''' Returns the email of the associate '''

### def get_batch_id(self)
''' Returns the batch_id of the associate '''

### def get_end_date(self)
''' Returns the end date of the associate '''

### def get_swat(self)
'''Returns the swot associated with the associate'''

### def get_status(self)
'''Returns the status of the associate'''

### def get_trainers(self)
'''Returns the trainers of the associate'''



### def set_salesforce_id(self, new_sfid)
'''Sets the salesforce id of the associate'''

### def set_email(self, new_email)
'''Sets the email of the associate'''

### def set_batch_id(self, new_bid) 
'''Sets the batch_id of the associate'''

### def set_manager_id(self, new_mid)
'''Sets the manager_id of the associate'''

### def set_end_date(self, new_end)
'''Sets the end date of the associate'''

### def set_swot(self, new_swot)
'''Sets the swot associated with the associate'''

### def set_status(self, new_status)
'''Sets the status of the associate'''

### def to_dict(self)
'''Creates a dict from an instance of an Associate'''

### def from_dict(cls, input_associate)
'''Creates an instance of an associate from a dictionary input'''