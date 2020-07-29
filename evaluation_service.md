## '''This module is used to pull data from the Caliber assessment-controller, grade-controller and note-controller'''

These methods are each called in caliber_processing in the get_batch_and_associate_spider_data method which uses the unique associate email to retrieve the associate's spider data and batch's spider data.

### def get_associate_spider_data(batch_id, associate_email)
'''This method hits the Caliber evaluation-controller/grades/reports/{batchId}/spider/{associateEmail} with a get request to get spider graph information about an associate'''


### def get_batch_spider_data(batch_id)
'''This method hits the Caliber evaluation-controller/grades/reports/{batchId}/spider with a get request to get spider graph information about a batch'''

