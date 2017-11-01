In order to run this application, you must first clone it into a directory.
Have in mind that python3, django and python social auth must be installed (links present in [Technologies](https://github.com/fmarques94/E-Voting-on-Fenix/wiki/Technologies)). It is important to read how to configure the database at the following [link](https://github.com/fmarques94/E-Voting-on-Fenix/wiki/Database).

To launch the system, it is necessary to first launch the Credential Authority which is present in the RegistrationServer folder. Access this folder and input the following into a command line.

    python manage.py runserver ipAddress:port

After launching the Credential Authority it is time to start the Voting Server. Go to VotingSite/VotingSite and in the settings.py file changed the value of the CREDENTIAL_AUTHORITY. After changing that, it is time to start the server. Just open a terminal in the VotingSite root folder and run the command:

    python manage.py runserver ipAddress:port

After this, the application is operational and running on the you can access it on the ipAddress and port choosen for the Voting Server.