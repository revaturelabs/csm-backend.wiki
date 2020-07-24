## Route: Batches.py

### @api.route('/batches')
This allows swagger to automatically create documentation on the routes.

### @api.doc
This allows swagger to automatically create documentation on the routes.

### Class BatchRoute(Resource)
Part of allowing swagger to automatically document and used to route the requests for batches

### def get(self)
defines the GET requests sent by the front-end for '/batches'. it queries the database before sending the information to processing to process the information. Last it returns all the data back to the front.

### Class BatchIndividualRoute(Resource)
Part of allowing swagger to automatically document and used to route the requests for batches

### def get
defines the GET requests sent by the front-end for `'/batches/<batchID>'`. it queries the database before sending the information to processing to process the information. Last it returns all the data back to the front.
