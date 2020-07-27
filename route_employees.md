## Route: Employees.py

### @api.route('/employees')
Part of allowing swagger to automatically document and used to route the requests for employees

### @api.doc
Part of allowing swagger to automatically document and used to route the requests for employees

### Class EmployeeRoute(Resource)
Part of allowing swagger to automatically document and used to route the requests for employees

### def get(self)
defines the GET requests sent by the front-end for '/employees'. 

### Class EmployeeManagerRoute(Resource)
Part of allowing swagger to automatically document and used to route the requests for /manager/manager_id requests

### def get(self)
defines the GET requests sent by the front-end for '/manager/manager_id'. 


### Class EmployeeIdRoute(Resource)
Part of allowing swagger to automatically document and used to route the requests for /employees/user_id requests

### def get(self)
defines the GET requests sent by the front-end for '/employees/user_id'. 

### def post(self, user_id):
defines the POST Srequests sent by the front-end for /employees/user_id requests

### Class EmployeeIdEvaluationsRoute(Resource)
Part of allowing swagger to automatically document and used to route the requests for employee/user_id/evaluations requests

### def get(self)
defines the GET requests sent by the front-end for 'employee/user_id/evaluations'. 