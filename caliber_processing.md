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

This function takes in a batch that just promoted and checks the managers' current assigned batches to determine if a load balance needs to occur. To determine if a load-balance is needed, it first gets all the managers and their respective count of associates assigned to them. A sorted list of managers is made based on their total current associate counts and the disparity between the two managers is checked with the least number of associates is checked. If the disparity is greater than or equal to 20%, the batch is automatically assigned to the manager with the least number of associates assigned to them.

If no such load balance is needed, the batch is assigned to the manager based on the batch's location. The manager handling the location the newly promoted batch is in gets assigned the associates in that batch. To determine this, the function loops through the managers, checking the locations they handle against the location of the batch. Once a manager is assigned the batch, their manager id is returned.

Gets called in get_new_graduates in caliber_processing.py.

### get_new_graduates(batch)
'''Processes current batches in Caliber to return batches updating within the next week'''

This function takes in a batch object and returns a list of associate objects in that batch. To do this, this function determines the dates for the next run of promoted batches and checks the end_date of the batch to make sure it is in the 7 day period of the planned pull of associates from caliber. The batch endDate is converted to a string end_date. If that end time is in that 7 day range, trainer names from that batch are appended to a trainer list and attached to each associate object in that batch. 

The manager_id is determined by calling the assignment_weight() function that returned manager_id is used to update the batches that the staging manager has been assigned. After assigning the batch to the corresponding manager based on manager_id, a list of Associate objects is returned. The Associate objects each contain an associate salesforce id, their name, their email, their batch_id, the newly assigned manager_id, the newly assigned trainers, and the newly assigned end_date.

Gets called in create_associates_from_scheduler in associates_db.py

### get_batch_and_associate_spider_data(associate_email, batch_id)
'''Gets associate spider data from an associate email'''

This function takes in an associate email and batch_id and returns the average batch spider data and the associate's spider data. To do this, it calls methods in evaluation_service and uses json.loads() to parse the returned data for both the batch_spider_data and the associate_spider_data. It then returns both of those variables.

Gets called in the get() method of the EmployeeIdEvaluationsRoute of employees.py.

### get_batch_info(batch_id)
'''Gets high-level batch info from caliber'''

This function takes ina batch_id to find that batch's information and return it. Batch information includes, the trainers, the promotion date, the batch name, the batch skill, and the associates in that batch. A call to training_service.get_batch_by_id is made to get the batch information which is then placed in a dictionary, to_return, that is then returned.


Gets called in the each of the classes BatchRoute and BatchIndividualRoute get() methods in batches.py.
