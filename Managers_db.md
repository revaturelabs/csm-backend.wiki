# Database Modules

## Managers

### DB = DatabaseConnection()
'''This is used as a singleton object that handles database connection and collection references'''

### _managers = DB.get_managers_collection()
'''This is used to reference the managers collection and its data being processed within the src.data.data DatabaseConnection enforcing the guidelines of a singleton database connection structure. The function get_managers_collection is held within the DatabaseConnection class in src.data.data'''

### 