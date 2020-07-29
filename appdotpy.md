## app.py

### Initialize the scheduler
    #Initialize the scheduler
    scheduler = BackgroundScheduler()
    scheduler.add_job(func=create_associates_from_scheduler, trigger="cron",
                      day_of_week='fri', hour=18)
    scheduler.start()
    atexit.register(lambda: scheduler.shutdown())

This will initialize the scheduler 'cron job' that will create a trigger on Friday at 1800 hours (5pm) to grab any newly promoted associates and insert them into the database.

