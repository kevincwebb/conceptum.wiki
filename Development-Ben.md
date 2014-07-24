#### Contents
[Interviews](https://github.com/kevincwebb/conceptum/wiki/Development-Ben#interviews)  
[User Privileges](https://github.com/kevincwebb/conceptum/wiki/Development-Ben#user-privileges)  
[South](https://github.com/kevincwebb/conceptum/wiki/Development-Ben#using-south-migrations)  
[Testing](https://github.com/kevincwebb/conceptum/wiki/Development-Ben#testing)  
[Forms](https://github.com/kevincwebb/conceptum/wiki/Development-Ben#forms)  
[Running multiple CI's on one site](https://github.com/kevincwebb/conceptum/wiki/Development-Ben#running-multiple-cis-on-one-site)

# Interviews
This app allows contributors to upload interviews to the site.  Offline, contributors will conduct interviews with experts (and maybe students) and record their response.  Then, they will use the interviews app to add the interview to the website.

### Models
An interview is typically comprised of 2 models: an interview and many excerpts.  The interview holds basic information about the interview.  An excerpt has a ForeignKey to an interview object, a GenericForeignKey to some sort of "topic", and a text field for holding the interviewee's response to the given topic.  With this structure, it is easy to view an interview and its associated excerpts, and also easy to view all excerpts about a single topic.

#### Interview
* **interviewee**  
* **date_of_inerview**  
* **uploaded_by** - this is set in the AddForm save method  
* **date_uploaded** - models.dateField(auto_now_add=True), this is set automatically when the object is created

#### Excerpt
* **interview**  
* **response**  
* these three fields are for the [generic relation](https://docs.djangoproject.com/en/1.6/ref/contrib/contenttypes/#generic-relations):
    * **concent_type**  
    * **object_id**  
    * **content_object**

To get a queryset of all excerpts for an interview `interview`, use 

    interview.excerpt_set.all()

To get a specific excerpt (or a filtered queryset) is more difficult than it would be with a regular ForeignKey.  Given an interview `interview` and a topic `topic`:

    from django.contrib.contenttypes.models import ContentType

    topic_type = ContentType.objects.get_for_model(topic) # you can use an instance or class
    excerpt = Excerpt.objects.get(interview=interview,
                                  content_type__pk=topic_type.id,
                                  object_id=topic.id)



# User Privileges
It is important that we are all in agreement about how we limit user access to the site.  We don't want a group and boolean field that check exactly the same thing.  If anyone has different notions of how this does/should work let us know.

Jump to:  
[User-related Models](https://github.com/kevincwebb/conceptum/wiki/Development-Ben#user-related-models)  
[Hierarchy](https://github.com/kevincwebb/conceptum/wiki/Development-Ben#hierarchy-of-user-privileges)  
[Checking Privileges in Views](https://github.com/kevincwebb/conceptum/wiki/Development-Ben#how-to-check-user-privileges)  
[Groups](https://github.com/kevincwebb/conceptum/wiki/Development-Ben#where-do-groupspermissions-fit-into-this)  

## User-related Models
Just so we're on the same page about what the models do
### authtools.models.User
the 3rd party app 'authtools' provides our user model.  if you need to import the user model, do this at the top of your file

    from django.contrib.auth import get_user_model
    
    User = get_user_model()

this provides the email and name fields, and it extends django.auth.AbstractBaseUser which include fields for password, is_active, is_staff, is_superuser, and probably more.

### profiles.ContributorProfile
This is really poorly named.  I thought we would also have a BaseProfile, but we didn't need it.  Unfortunately the name was already in many places so I never changed it.  I don't know much about writing scripts but that may be a good idea.  For know just know that ContributorProfile represents any user's profile

This model has fields: is_contrib, institution, homepage, and text_info.  There are also fields interest_in_devel and interest_in_deploy which are only used in the user approval process.

Contributor has a one-to-one field with the User model.  If you have profile `p`, `p.user` is the associated user object.  The relationship also works backwards: if you have a user `u`, `u.profile` is the associated profile object.

### allauth.account.models.EmailAddress
allauth uses its own EmailAddress model that is associated with the User model by foreignkey.  Don't confuse this with the `email` field in the user model.  If you are not dealing with auth-related functionality, you probably don't need to know that EmailAddresses exist


## Hierarchy of User Privileges
This this is my understanding of user privileges.  I call them "privileges" to just to distinguish from "permissions" which are a specific type of django object.

* All Superusers are Staff; all non-Staff should not be Superusers.
* All Staff are Contributors; all non-Contributors are not Staff.
* All Contributors are Base Users; all non-Base users are not contributors.


Warning: It is possible to set `profile.is_contrib=False` and `user.is_staff=True` (or `is_staff=False` and `is_superuser=True`).  Don't do this.  For example, if you need to strip someone of their Contributor privilege, make sure to check Staff privilege and take it away as well.

### User
Everyone who visits the site is treated as a user.  If you are not dealing with user authentication, don't worry about Unverified or Inactive users.

##### Anonymous User
`user.is_authenticated = False`  
A user who is not authenticated (not logged in).  Anonymous users have almost no access to the site, except for pages like "home" and "about conceptum". Trying to access the rest of the site should redirect to login.

##### Unverified User
`emailaddress.verified = False`  
(this implies _`user.is_active = False`_)  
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
_Newly Implemented!_  
`user.profile.is_contrib = True`  

This is every user who is contributing to the CI.  So far, this is probably most users we have been dealing with.

Contributor privileges include
* Everything a Bass User can do
* All development related activity

The reason this field is in the ContributorProfile model and not the User model is that we are not defining our own User model, but using the model from authtools (see above).  We could extend this and make our own, but it is easy to get to this field.  As long as you have access to a user object that has a related profile (as all users should), you can access `user.profile` and thus get `user.profile.is_contrib`

`profile.is_contrib` defaults to `False`.  During user approval, users approved as Contributors will have this field set to `True`.  If you ever give someone staff privileges, make sure to also set `is_contrib=True`.

##### Use method *can_contrib*() instead of field *is_contrib*
Like I've said, everyone who is staff should be contrib, but to protect against the case where a staff has not been assigned contrib, use `profile.can_contrib()` to check for contrib privileges instead of `profile.is_contrib`.  This method returns `True` if and only if `profile.is_contrib==True` OR `profile.user.is_staff==True`



### Staff
`user.is_staff = True`

For most purposes, Staff is the highest privileges on our site.  All Staff users are Contributors.  There should never be a user with `is_staff=True` and `profile.is_contrib=False`.

examples of Staff privileges:
* approve/reject pending users (custom_auth app).
* edit any interviews (interviews app). Most users can only edit interviews that they themselves uploaded
* can view the admin page

There is currently no way to modify `is_staff` except by using the admin page.  A Superuser would have to do this.  I think this is okay design, because there will be very few staff users.  We could change create functionality to modify this field within the conceptum site, though.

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
_Almost every page on our site right now should check if user is authenticated and can contribute_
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




# Using South migrations
I _think_ this is right. But I'm certainly not certain. It will take some playing with

### The right way
#### Creating or pulling a new model (the first migration)
1. When you make a new model, add it to south before doing syncdb.

        $ python manage.py schemamigration appname --initial

    This migration will be called 0001_initial.py.  It will be pushed to the repository and no one else will have to create it. I think we ran into problems because I incorrectly told everyone to do this step, so we had multiple initial migrations.  If you are pulling someone else's model, don't do step 1--start with step 2.

1. After you create or pull the new model and its migration, migrate it

        $ python manage.py migrate appname

    if you ran syncdb before migrating for the first time, you have to use --fake

        $ python manage.py migrate appname --fake

1. Now you are allowed to syncdb. But you don't have to, because syncdb doesn't sync apps that use migrations.

Basically, anytime you pull you should run migrate, then syncdb.  No app is managed by both, but if someone has just added a new app to south it's best to migrate first.  Otherwise that app will be syncdb'd and then you'll have to use migrate --fake for that app.

#### Updating a model
1. If you add a new field to a model, you need to create a migration.

        $ python manage.py schemamigration newapp --auto

    Again, only one person should do this and everyone will just pull the same migration

1. Now migrate

        $ python manage.py migrate appname

### Changing a model that is already in the database but not in South

You will get an error!  **OperationalError: no such column: appname_model.newfield**

#### You need to add your app to South:
1. don't change the fields yet, or comment them out

        $ python manage.py schemamigration appname --initial
        $ python manage.py migrate appname --fake

1. change/uncomment the fields

        $ python manage.py schemamigration appname --auto
        $ python manage.py migrate appname

1. Push your code, then everyone else only needs to run

        $ python manage.py migrate appname

_references_  
The accepted answer here: http://stackoverflow.com/questions/9373871/django-migrate-table-forum-user-already-exists  
also you can see: http://south.readthedocs.org/en/latest/tutorial/part1.html#the-first-migration

### If migrations are bad... (e.g. profiles)

This is pretty much identical to the stackoverflow 1 reference.  This will delete all of our old migrations and set us up with a fresh 0001_initial.py file that makes our database look like it does now.

One person does this

    rm -r appname/migrations
    python manage.py schemamigration appname --initial
    python manage.py migrate <app-name> 0001 --fake  --delete-ghost-migrations

Push changes to repository, then everyone else runs

    python manage.py migrate <app-name> 0001 --fake --delete-ghost-migrations

Make sure you don't add anything new between the time you last migrated everywhere else and you reset things or the new 0001 migration won't match up with the schema!

Note: Two-scoops recommends adding a note to the README file that says in which commit we deleted the migrations.

_references_  
[stackoverflow 1](http://stackoverflow.com/questions/12822584/how-to-reset-south-migrations-to-capture-the-current-state-of-my-django-models/12823039#12823039)  
[stackoverflow 2](http://stackoverflow.com/questions/4625712/whats-the-recommended-approach-to-resetting-migration-history-using-django-sout) (check out the answer by hobs)

# Testing
### some good resources:  
* 2-scoops chapter 20 p.245  
* polls tutorial: https://docs.djangoproject.com/en/1.6/intro/tutorial05/  
* more detailed info: https://docs.djangoproject.com/en/1.6/topics/testing/
    * I'd recommend reading all of ["Writing and running tests"](https://docs.djangoproject.com/en/1.6/topics/testing/overview/) and the first part of ["Testing tools"](https://docs.djangoproject.com/en/1.6/topics/testing/tools/) to get familiar with the client. And keep going back to the tools document as a reference, there is a lot of info there.

### Basic setup
I'm using the SimpleTestCase class.  All you need to do is `from django.test import SimpleTestCase`, then subclass SimpleTestCase, and everything you need is included.  There are other classes for other specific things, see [tools](https://docs.djangoproject.com/en/1.6/topics/testing/tools/) (same link as above)

### Examples

A very basic view test might look like this:

    def test_login(self):
        response = self.client.get('/accounts/login/')
        self.assertEqual(response.status_code, 200)

We can also check if the login form works...

        response = self.client.post('/accounts/login/', {'login': 'test@email.com', 'password': 'password'})
        self.assertRedirects(response, '/accounts/profile/')
        self.assertEqual(self.client.session['_auth_user_id'], user.pk)

USEFUL FUNCTION: [login](https://docs.djangoproject.com/en/1.6/topics/testing/tools/#django.test.client.Client.login)

        self.client.login(email='test@email.com', password='password')

for pages that require authenticated users, a good test structure is to first try to access the page, and make sure it redirects or fails, then login and make sure the page does what it is supposed to do


# Forms
Here are some things I've learned about forms.  Hopefully this information is helpful, or at least not misleading.  If nothing else, the links are very good references.

### first...
[a good short tutorial on forms](http://effectivedjango.com/tutorial/forms.html)

[django documentation on forms](https://docs.djangoproject.com/en/dev/topics/forms/) (more detailed than the effectivedjango tutorial)

## writing your own form

Custom forms should subclass from a class in django.forms (usually forms.Form, I think)

Say you wanted to add a field for email to your custom form class, you could write:

    email = forms.EmailField(label = _("E-mail"),
                             max_length=255,
                             widget=forms.TextInput(attrs={'type': 'email',
                                                           'placeholder': _('E-mail address')}))

Now django knows that this is a field, because (as I understand it) it is added to a dictionary `fields` in `forms.Form`. If you use form.as_p() or iterate through fields in a template, email will now show up on the rendered page.  You can look [here](https://docs.djangoproject.com/en/1.6/ref/forms/fields/) for a list of all the field types and the arguments they take.  (Note, the underscore is for translation; add this import statement to your form class: `from django.utils.translation import ugettext_lazy as _`)

#### widgets

Use [widgets](https://docs.djangoproject.com/en/1.6/ref/forms/widgets/) to customize html rendering. Instead of writing something like 

    <input id="id_email" name="email" placeholder="E-mail address" type="email" class="form-control">

into the html code, you can include it in the form.  See above where 'type' and 'placeholder' are set.  Haven't tried this yet but adding `'class': 'form-control'` to the widget should work to make it bootstratp style.  I think that `id="id_email"` in generated automatically.  All of the built-in field classes have a default widget.

#### validating and using data

Forms also can be used to [validate](https://docs.djangoproject.com/en/1.6/ref/forms/validation/) and clean data (I think those are two separate things).  Write a `clean_<field>` method which checks that the input is acceptable, and this will be called automatically.  Use generic `clean` method to check multiple fields against each other (e.g. password1 and password2).

Cleaned data goes into the list cleaned_data[].  Now you can use that data:

    user = app.models.EmailUser()  # create your user
    email = self.cleaned_data.get('email')  # self here refers to the form
    setattr(user, 'email', email)
    user.save() 

The above code might be in a save or signup method in your form.  Or it might be elsewhere, e.g. allauth has a file called adapter with a save_user() method which takes a form as one of its arguments.



#### Links referenced above
http://effectivedjango.com/tutorial/forms.html/

https://docs.djangoproject.com/en/dev/topics/forms/

https://docs.djangoproject.com/en/1.6/ref/forms/fields/

https://docs.djangoproject.com/en/1.6/ref/forms/widgets/

https://docs.djangoproject.com/en/1.6/ref/forms/validation/

## Model Forms

https://docs.djangoproject.com/en/1.6/topics/forms/modelforms/#selecting-the-fields-to-use

The link explains everything you need to know. You could do something like this:

    from django.forms import ModelForm

    class NodeCreationForm(ModelForm):
        class Meta:
            model = ConceptNode
            fields = ['text']

## FormView

If you use class-based views, all you need to do is this

    from django.views.generic import FormView

    class EditProfileView(FormView):
        template_name = 'profiles/edit.html'
        form_class = EditProfileForm
        success_url = reverse_lazy('profile')

[(why reverse lazy?)](https://docs.djangoproject.com/en/1.5/ref/urlresolvers/#reverse-lazy)

#### form_valid(self,form)
The form_valid method is called if the form is valid. I used it to pass the request into the
form so that I could access request.user in a save() method that I wrote.

in EditProfileView:

        def form_valid(self, form):
            form.save(self.request)
            return HttpResponseRedirect(self.get_success_url())

in EditProfileForm:

        def save(self, request):
            user = User.objects.get(pk=request.user.id)
            user_name = self.cleaned_data.get('name')
            if user_name:
                user.name = user_name
                messages.add_message(request, messages.INFO, 'Name successfully updated.')
                user.save()

## Using initial values in forms
http://stackoverflow.com/questions/1993014/passing-kwargs-to-django-form
http://stackoverflow.com/a/14656536

# Running multiple CI's on one site
I once spent some time looking around for ways to do this, before I knew that we are not trying to do this yet.  Here are some links I found, saving them here in case someone ever wants to try to do this.  Ordered by usefulness, more or less.

https://docs.djangoproject.com/en/1.6/ref/contrib/sites/  
http://www.two-legs.com/2011/08/creating-a-dynamic-multisite-using-django/  
https://github.com/ecometrica/django-multisite  
http://michal.karzynski.pl/blog/2010/10/19/run-multiple-websites-one-django-project/  
http://blog.hackedexistence.com/the-power-of-django-9-websites-1-database  
https://readthedocs.org/projects/django-partitions/  