Thursday, July 3

## Auth Workflow:

1. User Registers
1. User gets email confirmation email
1. User verifies email and account is marked as is_verified
1. Staff Approves User as Type of user at /accounts/pending/ and account is marked as is_active. (Cannot happen until user verifies email address) 
1. User receives email saying that they can now login


_edit by Ben: to clarify #3, the EmailAdress model (in allauth.account.models), which has a ForeignKey relationship to our User model, has a boolean field "verified"--this is the field that is marked here_


## Permissions:

https://docs.djangoproject.com/en/dev/topics/auth/default/#topic-authorization

Once the users are separated into groups, adding permissions to those groups is straightforward. See above tutorial. 


## Emails

Emails are sent from custom_auth/views approve and reject functions. At the moment these email templates are in custom_auth/email but maybe should be moved to be with the other templates. Changing the location of the email templates would involve changing the paths in the approve and reject functions. 


9/12/14
##General model relations map
<a href="http://imgur.com/oG3HzIA"><img src="http://i.imgur.com/oG3HzIA.jpg" title="Hosted by imgur.com" /></a>
##Survey app

###Workflow

1. Contributors select a concept to create a question for
2. They see a list of all interview excerpts about that concept and use those to inform their question creation. The questions can be either multiple choice or free response. 
3. Created questions can be viewed and edited. They can also be reverted back to a previous version if they have been edited. 
4. Once enough questions have been made, an administrator can go through and select questions for the final version of the survey. This final version can be viewed by anybody, but questions can only be deleted by an administrator. 

### A note about version control & index templates / forms

In order to customize the layout of the page, I spent a lot of time making templates for the survey app. All of the pages with the scrollable tables were made by hand. In retrospect, it would have been more robust had I done this process using django forms to generate the template instead. For future development I would recommend against doing it the way I did if avoidable. 


###  Issue With how Questions are deleted with version control:

When a question is created it is automatically assigned the next largest pk.
    If you create a question, say its pk = 5.
    Now you delete that question, and create another question. It is also given pk = 5
    because thats the next available pk. This isn't a problem until you try to revert to old
    versions of the question. The deleted question will appear under old versions
    of the current question even though it isn't actually a version of same question.
    
This isn't an issue if the question you delete isn't the newest one.
    If you have questions with pk = 1, 2, 3, 4, and delete question 2, then create
    a new question, you will now have questions with pk= 1, 3, 4, 5, which does not create this issue.
    
I partially fixed this problem by checking to make sure that question versions all belong to the same concept. That makes it so this problem only happens if the deleted question and the new question belong to the same concept. 

Could probably fix by creating a custom form to handle deleting the questions.
If the pk of the question being deleted is equal to FreeResponseQuestion.objects.all().order_by("-id")[0].id
 then it is going to cause the version problem. The logic to fix this could also be put in the FreeResponse/MultipleChoice Add views. 
    