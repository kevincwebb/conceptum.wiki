# Exam
_note: I focused on the distribution aspect of this app, and that is what I am documenting in detail. Someone else will need to take care of documenting other aspects of this app. Also, this app and the survey app are very related and may need to be combined, or certain parts may need to be moved from the survey app to this app. --Ben_


The Exam app is a way to distribute Exams and Surveys to students and save their responses. Contributors will create, edit, discuss, and vote on questions, which will be version controlled. Each question is linked to a concept (and each concept falls under the umbrella of a larger module). This allows the exam to be separated by modules, so that a professor can select the parts of the exam relevant to their course.

## Two Apps in One
Checkout [[Url Namespaces]] to see how this app is used for both surveys and CIs

## Distribution overview
A distributor (a professor currently teaching the course) will input information about the course, choose which modules to include, set an expiration date, input a list of emails, and send the test. Each student will receive an email with a unique link to take the test. After a student has submitted an exam, that link cannot be reused.

In more detail: after entering course information and selecting modules, a ResponseSet is created. This is the root object for all of the individual ExamResponses that will be sent to students. Now, the distributor can view a page for that ResponseSet and input emails to send out the test. For each email, n ExamResponse is created with a unique key that will be part of the link. Also created for each email are FreeResponseResponse and MultipleChoiceResponse objects for each question in the selected modules. The distributor can see what students have submitted exams and which students have not. Exams can be re-sent to unresponsive students, and new emails can be added.


## Models
### Exam
Represents a collection of questions that can be used as a concept inventory, survey, or other form of exam.

### Question
Abstract base class that represents one question within an exam.

Questions are linked to Concepts by GenericForeignKey, which is comprised of 3 fields: content_type, content_id, and concent_object. See[Django Generic Relations](https://docs.djangoproject.com/en/1.6/ref/contrib/contenttypes/#id1) for more explanation of these.
#### FreeResponseQuestion
Doesn't provide any new fields to the Question class
#### MultipleChoiceQuestion
Only adds one field, a boolean 'randomize'
##### MultipleChoiceOption
Related by ForeignKey to a MultipleChoiceQuestion

### ResponseSet
When an instructor distributes an exam, the individual exams (ExamResponse) are all connected to one ResponseSet that holds information for that distribution.

First, a ResponseSet is created with course and instructor information and modules are selected.  Then, emails are supplied and an ExamResponse is created for each email address.  Each ExamResponse has a ForeignKey relationship with the ResponseSet.

**created**  
**instructor**  
**course**  
**pre_test** - True  implies the test was given as a pre_test, and a post_test should follow. False implies the test was given as a post-test (there may not have been a pre-test).  
**exam** - ForeignKey to an Exam object  
**modules** - has not been implemented. Will likely be a ManyToManyField with a module object or equivalent.

### ExamResponse
A model for distributing and saving a student's responses to an exam.  Specific responses to questions are stored in QuestionResponses.  To get a queryset of QuestionResponses associated with an ExamResponse, use self.freeresponseresponse_set or multiplechoiceresponse_set

**key** - Every ExamResponse has a unique 64-digit key. Use objects.create() to create a new ExamResponse with an automatically generated key. This field is the primary_key for this model.  
**response_set** - ForeignKey to the ResponseSet this ER is associated with.  
**respondent** - Email address the ER was sent to.  
**expiration_datetime** - If the ER has expired, it should not be available for a student to access.  Expired, unsubmitted responses can be deleted by a staff user.  
**sent** - This field is set in the send() method.  
**submitted** - Date submitted.  Defaults to None, which means that this ER has not been submitted yet.  If submitted is not None, it should not be available.  

### QuestionResponse
Abstract base class for *Response models.  Subclasses should define a "question" field that is a ForeignKey to a *Question model.

#### FreeResponseResponse
Records the response to a FreeResponseQuestion

#### MultipleChoiceResponse
Records the response to a MultipleChoiceQuestion

## TODO
* connect this app with the surveys app
* incorporate stage management into this app, once Stages app is available.  i.e., an exam (there will probably only be one exam and one survey) should only be available for distribution once it has been finalized and we are in the distribution stage.
* Exams are supposed to be modular, so distributors should be able to select which modules to include. Because stage 1 (choosing concepts) is not finished, we weren't sure how to implement this yet.
* optional: auto-delete expired exams. Right now, staff users have access to the CleanUpView, where they can manually delete expired exams.  [This SO post](http://stackoverflow.com/a/11789141) might be a good place to look for tips.