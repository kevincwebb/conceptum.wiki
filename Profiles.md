# Profiles

This app is pretty simple.  There is one model, ContributorProfile, that records some extra information not already found in the Authtools User model.

For more detailed information on types of users and their permissions, see [[Development Ben]] (User Privileges)

## Models
### ContributorProfile
#### Fields
**user** - ForeignKey to settings.AUTH_USER_MODEL (which is currently authtools.models.User)  
**is_contrib** - A boolean to record whether a user has contributor permissions  
**institution**  
**homepage**  
**text_info**  
**interest_in_devel** - only used during account registration and approval  
**interest_in_deploy** - only used during account registration and approval