## '''This module is used to pull information from the Caliber associate-controller and Caliber batch-controller'''

### batch_current
'''this method hits the Caliber batch-controller/batch/current with a get request to get information about all current batches'''

Returns all current batch information from the external api Caliber's  /batch/current

### get_batch_by_id(batch_id)
''' this method hits caliber batch-controller/batch/{batchId} with a get request to get information on specific batches'''

Returns information on a specific batch from calling the external api Caliber's /batch/{batchId}


