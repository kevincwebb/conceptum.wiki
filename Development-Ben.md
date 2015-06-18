#### Contents
[South](https://github.com/kevincwebb/conceptum/wiki/Development-Ben#using-south-migrations)  
[Testing](https://github.com/kevincwebb/conceptum/wiki/Development-Ben#testing)  
[Forms](https://github.com/kevincwebb/conceptum/wiki/Development-Ben#forms)  
[Running multiple CI's on one site](https://github.com/kevincwebb/conceptum/wiki/Development-Ben#running-multiple-cis-on-one-site)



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

        $ python manage.py schemamigration appname --auto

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