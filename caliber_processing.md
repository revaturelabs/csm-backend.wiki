## '''This module is the driver that calls and processes from caliber'''

### get_qc_data(associate_id)
'''This function gets qc data from caliber from a salesforce id'''

Takes in an associate's salesforce id and returns an array of dictionaries containing skill, score, and content from each note. 
Each note that has content associated with it is then broken into it's components and assigned to corresponding variables: \
content = note['content']\
score = note['technicalStatus']\
week = note['week']\
batch_id = note['batchId']\
skill = qc_service.get_qc_category(batch_id, str(week))

Most information comes directly from the note, though each skill had to be retrieved from get_qc_category in qc_service. That required the batchId and the week from the note to be sent in to retrieve the skill associated with that particular note. That skill was then assigned to the skill variable and a dictionary containing skill, score, and content was then appended to an array of dictionaries, called process_data, containing these details for each of the notes. \
Gets called in the EmployeeIdEvaluationRoute get() method of employees.py to get the qc_data for that associate.

### assignment_weight(this_batch)
'''This function determines which manager to assign batches on depending on the current number of already assigned associates, as well as by location preference'''

### get_new_graduates(batch)
'''Processes current batches in Caliber to return batches updating within the next week'''
This function takes in a batch object containing the and returns a list of associates in that batch. 

### get_batch_and_associate_spider_data(associate_email, batch_id)

### get_batch_info(batch_id)