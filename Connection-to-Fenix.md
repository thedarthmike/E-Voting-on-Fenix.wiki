Connection to Fenix occurs using the Python Social Auth. 
This connection is done on the the Voting Server (present in the VotingSite folder.)

In the VotingSite/VotingSite folder we can see the file FenixOAuth2.py. This is a custom backend used by python social auth in order to connect to Fenix. In this backend, it is some information, like the authorization url, access token url and other used to connect to Fenix Oauth2 service. This file also has some functions which fetch the base information of the user.

In order to change the application from connecting to Fenix to another Oauth2 Service, it is necessary to change the AUTHENTICATION_BACKENDS in the settings.py file to the backend you wish to use. Python Social Auth provides some default backends which are available in their documentation.

Keep in mind to also change the SOCIAL_AUTH_PIPELINE since it currently has some custom methods that are run. Finally, it is necessary to add the client key and secret which is given by the application you are trying to connect to when you register the project to use Oauth2.