# User Privileges
Jump to:  
[User-related Models](https://github.com/kevincwebb/conceptum/wiki/Development-Ben#user-related-models)  
[Hierarchy](https://github.com/kevincwebb/conceptum/wiki/Development-Ben#hierarchy-of-user-privileges)  
[Checking Privileges in Views](https://github.com/kevincwebb/conceptum/wiki/Development-Ben#how-to-check-user-privileges)  
[Groups](https://github.com/kevincwebb/conceptum/wiki/Development-Ben#where-do-groupspermissions-fit-into-this)  

## User-related Models
### authtools.models.User
the 3rd party app 'authtools' provides our user model.  if you need to import the user model, do this at the top of your file

    from django.contrib.auth import get_user_model
    
    User = get_user_model()

The User model provides the email and name fields, and it extends django.auth.AbstractBaseUser which include fields for password, is_active, is_staff, is_superuser, and probably more.

### profiles.ContributorProfile
This is poorly named.  I thought we would also have a BaseProfile, but we didn't need it.  Unfortunately the name still remains.  I don't know much about writing scripts but that may be a good idea.  For now just know that ContributorProfile represents any user's profile

This model has fields: is_contrib, institution, homepage, and text_info.  There are also fields interest_in_devel and interest_in_deploy which are only used in the user approval process.

Contributor has a one-to-one field with the User model.  If you have profile `p`, `p.user` is the associated user object.  The relationship also works backwards: if you have a user `u`, `u.profile` is the associated profile object.

### allauth.account.models.EmailAddress
allauth uses its own EmailAddress model that is associated with the User model by foreignkey.  Don't confuse this with the `email` field in the user model.  If you are not dealing with auth-related functionality, you probably don't need to know that EmailAddresses exist.


## Hierarchy of User Privileges
I call them "privileges" just to distinguish from "permissions" which are a specific type of django object.

* All Superusers are Staff; all non-Staff are not Superusers.
* All Staff are Contributors; all non-Contributors are not Staff.
* All Contributors are Base Users; all non-Base users are not contributors.


**Warning:** It is possible to set `profile.is_contrib=False` and `user.is_staff=True` (or `is_staff=False` and `is_superuser=True`).  Don't do this.  For example, if you need to strip someone of their Contributor privilege, make sure to check Staff privilege and take it away as well.

### User
Everyone who visits the site is treated as a user.  If you are not dealing with user authentication, don't worry about Unverified or Inactive users.

##### Anonymous User
`user.is_authenticated = False`  
A user who is not authenticated (not logged in).  Anonymous users have almost no access to the site, except for pages like "home" and "about conceptum". Trying to access the rest of the site should redirect to login.  Students following a test link will also be Anonymous Users

##### Unverified User
`emailaddress.verified = False`  
(this implies `user.is_active = False`)  
When a user first creates an account, they receive an email with a link to verify their account.  Until they do so, the account is unverified.  This field is in `allauth.models.EmailAddress.`  

##### Inactive User
`user.is_active = False`  
After a new users has verified their account, they are added to a list of pending users.  When user is approved, `user.is_active = True`, and the user can log in and is a Base User

### "Base User"
`user.is_authenticated = True`  

Everyone using Conceptum (who is logged in) is a Base User.  There is no explicit "Bass User" model, field, permission, or group because this is every authenticated user of the site.  Checking if someone is a Base User is checking if they are logged in.

Base User Privileges include
* View their profile
* View the finished CI
* Deploy the CI to their classes

While the CI is being developed, there is not much that Bass Users can do.  They don't get to know much about the development process.

### Contributor
`user.profile.is_contrib = True`  

This is every user who is contributing to the CI.  So far, this is probably most users we have been dealing with.

Contributor privileges include
* Everything a Bass User can do
* All development related activity

The reason this field is in the ContributorProfile model and not the User model with the other permission fields is that we are not defining our own User model, but using the model from authtools (see above).  As long as you have access to a user object that has a related profile (as all users should), you can access `user.profile` and thus get `user.profile.is_contrib`

`profile.is_contrib` defaults to `False`.  During user approval, users approved as Contributors will have this field set to `True`.  If you ever give someone staff privileges, make sure to also set `is_contrib=True`.

##### Use method *can_contrib*() instead of field *is_contrib*
Like I've said, everyone who is staff should be contrib, but to protect against the case where a staff has not been assigned contrib, use `profile.can_contrib()` to check for contrib privileges instead of `profile.is_contrib`.  This method returns `True` if and only if `profile.is_contrib==True or profile.user.is_staff==True`



### Staff
`user.is_staff = True`

For most purposes, Staff is the highest privileges on our site.  All Staff users are Contributors.  There should never be a user with `is_staff=True` and `profile.is_contrib=False`.

examples of Staff privileges:
* approve/reject pending users (custom_auth app).
* edit any interviews (interviews app). Most users can only edit interviews that they themselves uploaded
* can view the admin page

There is a "staff page" with links to all of the special things staff users can do.  The view and template for this page are in the innermost conceptum directory.

There is currently no way to modify `is_staff` except by using the admin page.  A Superuser would have to do this.  I think this is okay design, because there will be very few staff users.

### Superuser
`user.is_superuser = True`

All Superusers members are Staff.  There should never be a user with `is_superuser=True` and `is_staff=False`.

Superusers have all permissions.  They can use all features of the admin site, including adding, changing, and deleting models.  I think of Superusers as having greater scope than the site itself.  Within the code for the site, there shouldn't be anything that a Superuser can do that a Staff or someone with a specific permission can't do.

## How to check user privileges

You'll need to add a mixin (CBV) or decorator (FBV) to any view that should be restricted to contributors.  Here's how to do this...

### Login-required
#### with CBV
http://django-braces.readthedocs.org/en/v1.4.0/access.html#loginrequiredmixin

    from django.views.generic import TemplateView

    from braces.views import LoginRequiredMixin

    class SomeSecretView(LoginRequiredMixin, TemplateView):
        ...

#### with FBV 
https://docs.djangoproject.com/en/1.6/topics/auth/default/#the-login-required-decorator

    from django.contrib.auth.decorators import login_required

    @login_required
    def my_view(request):
        ...

### Contrib Required
_Most pages on our site should probably check if user is authenticated and can contribute_
#### with CBV

    from django.views import TemplateView

    from braces.views import LoginRequiredMixin
    from profiles.mixins import ContribRequiredMixin

    class SomeContributorView(LoginRequiredMixin,
                              ContribRequiredMixin,
                              TemplateView):
        ...

##### ContribRequiredMixin
Requires `request.user.profile.is_contrib==True`.  If false, raises a PermissionDenied / 403

#### with FBV
(I haven't actually tried this because I am using class based views)  
https://docs.djangoproject.com/en/1.5/topics/auth/default/#django.contrib.auth.decorators.user_passes_test

    from django.contrib.auth.decorators import user_passes_test

    def is_contrib(user):
        return user.profile.is_contrib

    # again, not having done this I'm not sure which needs to come first
    @login_required
    @user_passes_test(is_contrib)
    def my_view(request):
        ...

It would probably good for someone do make a decorator in the profiles app.  I don't know how to make decorators, but it would probably be only a couple lines and then anyone could just import `profiles.decorators.user_is_contrib` instead of defining the `is_contrib(user)` function in every file that needs it.

### Staff Required
#### with CBV
http://django-braces.readthedocs.org/en/v1.4.0/access.html#staffuserrequiredmixin

    from django.views import TemplateView

    from braces import views


    class SomeStaffuserView(views.LoginRequiredMixin,
                            views.StaffuserRequiredMixin,
                            TemplateView):

#### with FBV
similar to Contrib Required above.  Again, a custom decorator wouldn't be a bad idea.  This one could go in custom_auth.decorators.py.

### Some other ways to check
but it's probably better practice to use the design above.
#### CBV
you can apply function decorators to the dispatch method. You have to wrap them in the method_decorator decorator.  You can also do a check within the dispatch method.

    from django.views import TemplateView
    from django.contrib.auth.decorators import login_required
    from django.utils.decorators import method_decorator
    from django.core.exceptions import PermissionDenied

    class SomeRestrictedView(TemplateView):
        @method_decorator(login_required)
        def dispatch(self, *args, **kwargs):
            if not self.request.user.is_staff:
                raise PermissionDenied
            return super(SomeRestrictedView, self).dispatch(*args, **kwargs)

#### FBV

    from django.core.exceptions import PermissionDenied

    def MyView(request):
        if not request.user.is_staff:
            raise PermissionDenied
        ...

## Where do groups/permissions fit into this?
https://docs.djangoproject.com/en/1.6/topics/auth/default/#permissions-and-authorization

If you need to be assigning custom privileges to certain subsets of users, and these privileges don't have boundaries that are as clear as our core user hierarchy, I think this is the time to use groups. From what I have read, though, it looks like permissions are designed to deal with modifying model objects and/or using the admin sight.  It looks like all of the permissions are of the form `<appname>.change_<model>` (or add, or delete).  So I am cautious that trying to use groups would be a little hack-y.  I haven't ever tried though, so if it works, great.  See Eli's page for a little more on groups and how to create "fixtures".

If the permission you need is the same as `is_staff` or `is_contrib` though, don't create a group.  This would be redundant, and runs the risk that a user might be in a "staff" group but have `is_staff=False` because two different apps have different ways of determining a user's privileges.