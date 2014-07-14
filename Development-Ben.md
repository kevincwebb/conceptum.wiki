#### Contents
[South miscellaneous](https://github.com/kevincwebb/conceptum/wiki/Development-Ben#there-are-new-fields-in-the-profiles-model)  
[Testing](https://github.com/kevincwebb/conceptum/wiki/Development-Ben#testing)  
[Forms](https://github.com/kevincwebb/conceptum/wiki/Development-Ben#forms)  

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