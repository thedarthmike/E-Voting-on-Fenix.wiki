Currently both the servers are configured to use a sqlite database.
If you wish to change the database, it is necessary to change the following in the settings.py file:

    DATABASES = {
        'default': {
            'ENGINE': 'django.db.backends.sqlite3',
            'NAME': os.path.join(BASE_DIR, 'db.sqlite3'),
        }
    }

Depending on the database, it might be necessary to give extra information, like the port number, the user and other information. More details on this are present in the Django documentation.
The models used for the application are present in VotingSite/ElectionServer/models.py for the Voting Server or in RegistrationServer/Registration/models.py. In case changes are done in these files or in case you change the database, it is necessary to migrate these models to the database. To do so, go to the root directory of each of these servers, and open a terminal.

    python manage.py makemigrations

This command will stage the migration that need to happen for the applications and to apply these it is only necessary to run the following command:

    python manage.py migrate