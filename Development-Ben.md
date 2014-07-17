#### Contents
[South miscellaneous](https://github.com/kevincwebb/conceptum/wiki/Development-Ben#there-are-new-fields-in-the-profiles-model)  
[Testing](https://github.com/kevincwebb/conceptum/wiki/Development-Ben#testing)  
[Forms](https://github.com/kevincwebb/conceptum/wiki/Development-Ben#forms)  

# Permissions
_this section is currently being edited_
It is important that we are all in agreement about how we limit user access to the site.  We don't want a group and boolean field that check exactly the same thing. 

## User-related Models
Just so we're on the same page about what the models do
### authtools.models.User
the 3rd party app 'authtools' provides our user model.  if you need to import the user model, do this at the top of your file

    from django.contrib.auth import get_user_model
    
    User = get_user_model()

this provides the email and name fields, and it extends django.auth.AbstractBaseUser which include fields for password, is_active, is_staff, is_superuser, and probably more.

### profiles.ContributorProfile
this is really poorly named.  I thought we would also have a BaseProfile, but we didn't need it.  Unfortunately the name was already in many places so I never changed it.  I don't know much about writing scripts but that may be a good idea.  For know just know that ContributorProfile represents any user's profile

this provides fields for institution, homepage, and text_info. *(and, soon, is_contrib.)*  There are also fields interest_in_devel and interest_in_deploy which used in the user approval process.

Contributor has a one-to-one field with the User model.  If you have profile `p`, `p.user` is the associated user object.  The relationship also works backwards: if you have a user `u`, `u.profile` is the associated profile object.

### allauth.account.models.EmailAddress
allauth uses its own EmailAddress model that is associated with the User model by foreignkey.  Don't confuse this with the `email` field in the user model.  If you are not dealing with auth-related functionality, you probably don't need to know that EmailAddresses exist


## Hierarchy of User Rank
This has been my understanding of the ranks for sometime now.  I call them "ranks" to just to distinguish from "permissions" which are a specific type of django object. 

* All Superusers are Staff; all non-Staff should not be Superusers.
* All Staff are Contributors; all non-Contributors are not Staff.
* All Contributors are Base Users; all non-Base users are not contributors.


Warning: It is possible to set `profile.is_contrib=False` and `user.is_staff=True` (or `is_staff=False` and `is_superuser=True`).  Don't do this.  By default relationships will be nested.  If you need to strip someone of their Contributor privilege, make sure to check Staff privilege and take it away as well.

### User
Everyone who visits the site is a user.  If you are not dealing with user authentication, don't worry about Unverified or Inactive users

#### Anonymous User
`user.is_authenticated = False`  
A user who is not authenticated (not logged in).  Anonymous users have almost no access to the site, except for pages like "home" and "about conceptum". Trying to access the rest of the site should redirect to login.

#### Unverified User
`emailaddress.verified = False`  
(this implies _`user.is_active = False`_)  
When a user first creates an account, they receive an email with a link to verify their account.  Until they do so, the account is unverified.  This field is in `allauth.models.EmailAddress.`  

#### Inactive User
`user.is_active = False`  
After a new users has verified their account, they are added to a list of pending users.  When user is approved, `user.is_active = True`, and the user can log in and is a Base User

### Base User
`user.is_authenticated = True`
Logged in users.  Everyone using conceptum is a Base User.  There is no explicit "Bass User" model, field, permission, or group because this is every authenticated user of the site.

Base User Privileges include
* View their profile
* View the finished CI
* Deploy the CI to their classes

While the CI is being developed, there is not much that Bass Users can do.  They don't get to know much about the development process.

### Contributor
_note: this has not been implemented yet_  
`user.profile.is_contrib = True`  

This is every user who is contributing to the CI.  So far, this is probably most users we have been dealing with.

Contributor Privileges include
* Everything a Bass User can do
* 

The reason this field is in the ContributorProfile model and not the User model is that we are not defining our own User model, but using the model from authtools (see above).  We could extend this and make our own, but it is easy to get to this field.  As long as you have access to a user object that has a related profile (as all users should), you can access `user.profile` and thus get `user.profile.is_contrib`



You'll want to add a mixin (CBV) or decorator (FBV) to your view.

How to do this check with function-based views. (I haven't actually tried this because I am using class based views, but see [user_pass_test](https://docs.djangoproject.com/en/1.5/topics/auth/default/#django.contrib.auth.decorators.user_passes_test) on the django website)

    from django.contrib.auth.decorators import user_passes_test

    def can_contrib(user):
        return user.profile.is_contrib

    @user_passes_test(can_contrib)
    def my_view(request):
        ...



#### Staff
`user.is_staff = True`
For most purposes, staff is the highest rank on our site.  All staff members are contributors.  When a profile is created, `profile.is_contrib` defaults to `profile.user.is_staff`.  There should never be a user with `is_staff=True` and `profile.is_contrib=False`.

examples of staff privileges:
* approve/reject pending users (custom_auth app).
* edit any interviews (interviews app). Most users can only edit interviews that they themselves uploaded
* can view the admin page

#### Superuser
`user.is_superuser = True`
Superusers have all permissions.  They can use all features of the admin site.


## There are new fields in the profiles model
_a guide to added apps to South after they are already in the database_
#### important: do this before you pull
If you already pulled, and try to do anything involving the "profiles" app (like in the admin page), you will get an error:  
**OperationalError: no such column: profiles_contributorprofile.institution**

(Don't worry, there is a fix for this.)

#### We need to add the "profiles" app to South:
1. ( if you already pulled, open profiles/models.py and comment out line 17 `institution = ...` )
1. $ python manage.py schemamigration profiles --initial
1. $ python manage.py migrate profiles --fake
1. pull (or uncomment line 17)
1. $ python manage.py schemamigration profiles --auto
1. $ python manage.py migrate profiles

_references_  
The accepted answer here: http://stackoverflow.com/questions/9373871/django-migrate-table-forum-user-already-exists  
also you can see: http://south.readthedocs.org/en/latest/tutorial/part1.html#the-first-migration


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