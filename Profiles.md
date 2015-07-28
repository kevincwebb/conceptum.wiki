# Profiles

This app is pretty simple.  There is one model, ContributorProfile, that records some extra information not already found in the Authtools User model.

For more detailed information on types of users and their permissions, see [[User Privileges]]

## Models
### ContributorProfile
#### Fields
* **user** - ForeignKey to settings.AUTH_USER_MODEL (which is currently authtools.models.User)  
* **is_contrib** - A boolean to record whether a user has contributor permissions  
* **institution**  
* **homepage**  
* **text_info**  
* **interest_in_devel** - only used during account registration and approval  
* **interest_in_deploy** - only used during account registration and approval

#### Methods
* **can_contrib()** - returns `True` if `self.is_contrib` or `self.user.staff`


## Mixins
Use this mixins to easily restrict access to your CBVs. When using with LoginRequiredMixin, LoginRequiredMixin should be the first superclass.

Raising a PermissionDenied means that the user will see a 403 page.

### ContribRequiredMixin
Raises a PermissionDenied if `request.user.profile.can_contrib()` is false (or if the user is anonymous, in which case the user has no profile).

### StaffRequiredMixin
Raises a PermissionDenied if `request.user.is_staff` is false. Effectively the same as django-braces StaffuserRequiredMixin with `raise_exception=True`


## Test Tool
### set_up_user()
Because there are several steps to creating an activated, email-verified user, this function is useful for testing so that you don't need to worry about all of that.

Returns an activated, email-verified user with `is_staff=False` and `is_contrib=False`. The user's password is "password".  Will repeatedly return the same user (does not create a new database entry everytime), but will reset the `is_staff` and `is_contrib` fields.