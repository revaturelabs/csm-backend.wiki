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