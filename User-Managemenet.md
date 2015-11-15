# Page is under heavy construction :D
#User Management
Section is focused on work with django.user class.


## Django user overview
Django user itself has few informational fields like firstname, lastname adn email. User also has password and username field used for authentication.

## Authentication in web request
If you would like to get information about user, django provide session in request, which you can get by calling:

    request.user

So if you want to know, if user is authenticated, you can call something like that: 

    if request.user.is_authenticated():
        # Do something for authenticated users.
        ...
    else:
        # Do something for anonymous users.
        ...
