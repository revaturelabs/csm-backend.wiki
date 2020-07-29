## app.py

### Initialize the scheduler
    #Initialize the scheduler
    scheduler = BackgroundScheduler()
    scheduler.add_job(func=create_associates_from_scheduler, trigger="cron",
                      day_of_week='fri', hour=18)
    scheduler.start()
    atexit.register(lambda: scheduler.shutdown())

This will initialize the scheduler 'cron job' that will create a trigger on Friday at 1800 hours (5pm) to grab any newly promoted associates and insert them into the database.

### Initialize the CORS
    #Initialize CORS for cross origin requests for testing purposes
    CORS(app, resources={r"/*": {"origins": "*"}}, supports_credentials=True)

This sets up the CORS for the application, allowing requests to be accepted across varying ports or addresses

### Initialize and run API
    #Initialize and run the API
    api.init_app(app, version='0.0', title='Caliber Staging Module Backend',
                 description='The back end for the Caliber Staging Module')

Runs the application and prepares it to receive http requests.


### Import api models for cdocumentation and validation
    #Importing api models for documentation and validation.
    api.models[swot_item.name] = swot_item
    api.models[swot_fields.name] = swot_fields
    api.models[associate_model.name] = associate_model
    api.models[associate_model_short.name] = associate_model_short
    api.models[associate_model_manager_view.name] = associate_model_manager_view
    api.models[associate_evaluation_model.name] = associate_evaluation_model
    api.models[spider_data_model.name] = spider_data_model
    api.models[qc_note_model.name] = qc_note_model
    api.models[trainer_info_model.name] = trainer_info_model
    api.models[associate_model_trainer.name] = associate_model_trainer
    api.models[category_model.name] = category_model
    api.models[batch_model.name] = batch_model
    api.models[manager_model.name] = manager_model


Accesses router/models.py and triggers automatic documentation via swagger.

### Importing all the api routes.
    ''' Importing all the api routes. '''
    api.add_resource(BatchRoute, '/batches')
    api.add_resource(BatchIndividualRoute, '/batches/<string:batch_id>')
    api.add_resource(EmployeeRoute, '/employees')
    api.add_resource(CategoryRoute, '/categories')
    api.add_resource(EmployeeManagerRoute, '/employees/manager/<string:manager_id>')
    api.add_resource(EmployeeIdRoute, '/employees/<string:user_id>')
    api.add_resource(EmployeeIdEvaluationsRoute, '/employees/<string:user_id>/evaluations')
    api.add_resource(ManagerRoute, '/managers/<string:manager_id>')

accesses all files within router/ except for models.py and triggers automatic documentation via swagger.