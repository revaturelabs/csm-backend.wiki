## ''' This Module holds the functions that make calls to the qc-note-controller and the qc-category-controller '''

### get_note_headers(associate_id)\
'''This function is to get the week's summary for qc notes on an associate based on a given associate sales force id'''
This function takes in an associate id and makes a request to caliber to get the notes on each associate and returns a JSON with that information.
Gets called in caliber_processing.py in the get_qc_data method.

### get_qc_category(batch_id, week)\
'''this function takes a batch id and a week number and returns the topic for the week'''
This function takes in 