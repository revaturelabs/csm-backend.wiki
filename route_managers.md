## Route: managers.py

### @api.route('/managers/<str:manager_id>')
Part of allowing swagger to automatically document and used to route the requests for managers

### @api.doc
Part of allowing swagger to automatically document and used to route the requests for managers
### Class ManagerRoute(Resource)
Part of allowing swagger to automatically document and used to route the requests for managers

### def get(self)
defines the GET requests sent by the front-end for '/manager'. it queries the database before sending the information to processing to process the information. Last it returns all the data back to the front.

