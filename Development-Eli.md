Thursday, July 3

## Auth Workflow:

1. User Registers
1. User gets email confirmation email
1. User verifies email and account is marked as is_verified
1. Staff Approves User as Type of user at /accounts/pending/ and account is marked as is_active. (Cannot happen until user verifies email address) 
1. User receives email saying that they can now login


_edit by Ben: to clarify #3, the EmailAdress model (in allauth.account.models), which has a ForeignKey relationship to our User model, has a boolean field "verified"--this is the field that is marked here_

## Groups : 

I had to make a "Fixture" to set up the two user groups when you run syncdb. This file in in /conceptum/fixtures/initial_data.json. I hardcoded the primary keys for these in the .json file as 1 and 2, so can_contribCI is pk = 1 and can_useCI is pk = 2. 

Read about fixtures here: https://docs.djangoproject.com/en/dev/howto/initial-data/

You can reference these groups by pk, so this is important. Users are added to groups in Auth step 4, when their accounts are first made active. This is done in the custom_auth/views.py approve function, which is passed the group pk from the which_action function. 

## Permissions:

https://docs.djangoproject.com/en/dev/topics/auth/default/#topic-authorization

Once the users are separated into groups, adding permissions to those groups is straightforward. See above tutorial. 


## Emails

Emails are sent from custom_auth/views approve and reject functions. At the moment these email templates are in custom_auth/email but maybe should be moved to be with the other templates. Changing the location of the email templates would involve changing the paths in the approve and reject functions. 


