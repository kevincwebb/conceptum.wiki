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