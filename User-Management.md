Lazy Signup
-----------

Lazy signup allows to abstract from authenticated and hopefully-soon-signed-up users. As an example where is this behavior useful, consider the practice session: we want a user to start the practice without forcing them to sign up before, but we also want to record their progress and save it if they sign up after/during the practice session.

We are using [django-lazysignup](http://django-lazysignup.readthedocs.org/) package.
When you want to abstract some controller (Django view) from lazy users, use `@allow_lazy_user` annotation.
If the current user hasn't been authenticated yet, this will create a (temporary) account for them and so allows you to perform any operations with the current user as if they are normal authenticated users.

Example:
```python
## practice/views.py ##
from lazysignup.decorators import allow_lazy_user

@allow_lazy_user
def get_next_task(request):
    task = practice_service.get_next_task(student=request.user)
    return JsonResponse(task)
```

If you need to know, if the current user is lazy or not, you can use `lazysignup.utils.is_lazy_user` function (ant there is also `@require_nonlazy_user` annotation).

----

TODO: rework user management (both code and this wiki)

----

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

##Login
If you would like to login user, you have to get information about user authentication. After that user can be logged in with function login(request, user):

    if request.user.is_authenticated():
        login(request, user)
        #redirect on succesfull page
    else:
        #pop error message or do another stuff
        ...