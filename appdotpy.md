## app.py

### Initialize the scheduler
    #Initialize the scheduler
    scheduler = BackgroundScheduler()
    scheduler.add_job(func=create_associates_from_scheduler, trigger="cron",
                      day_of_week='fri', hour=18)
    scheduler.start()
    atexit.register(lambda: scheduler.shutdown())
