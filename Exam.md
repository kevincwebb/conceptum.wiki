# Exam

The exam app is used to develop and distribute exams. It is used for both surveys and CIs.

## Two Apps in One
The **kind** field records whether the exam is a survey or CI. Checkout [[Url Namespaces]] to see how this app keeps surveys and CIs separate.

## Development overview
A staff creates an exam, which by default is in the development stage. Contributors can create and edit questions, view a question's version history and revert to old versions. Version control is done using the app [[django-reversion]]. Contributors will discuss and rank questions. When this process is complete, a staff user can finalize the exam, selecting which questions to use and determining the question order. Once the exam is finalized, it is in the distribution stage. It is now "locked" - its questions can no longer be edited and it cannot be moved back into the development stage. For further development, a copy of the exam should be made. This way the exam can be revised as distribution data comes in, while preserving the distributed version of the exam.

## Distribution overview
A distributor (a professor currently teaching the course) will input information about the course, choose which modules to include, set an expiration date, input a list of emails, and send the test. Each student will receive an email with a unique link to take the test. After a student has submitted an exam, that link cannot be reused.

In more detail: after entering course information and selecting modules, a ResponseSet is created. This is the root object for all of the individual ExamResponses that will be sent to students. Now, the distributor can view a page for that ResponseSet and input emails to send out the test. For each email, an ExamResponse is created with a unique key that will be part of the link. Also created for each email are FreeResponseResponse and MultipleChoiceResponse objects for each question in the selected modules. The distributor can see what students have submitted exams and which students have not. Exams can be re-sent to unresponsive students, and new emails can be added.

_IMPORTANT NOTE: This app has a dependency on allauth for some of the behind-the-scences email generation in ExamResponse.send(). Maybe this isn't best practice, or is at least hacky, but we didn't want to re-write email generation since allauth already does it well._


## Models
In this section we elaborate on the models and some of their fields and methods
### Exam
Represents a collection of questions that can be used as a concept inventory, survey, or other form of exam.

##### Fields
* **name**
* **description**
* **randomize** - this boolean is set during exam finalization. If False, questions should be numbered. If True, question order is randomized for each distributed test.
* **stage** - an EnumField (from django-enumfield) that is either DEV, DIST, or CLOSED. An exam's related question objects can only be edited when it is in the DEV stage (the save() method in the Question model throws an IntegrityError if not)
* **kind** - an EnumField (from django-enumfield). There are two kind of exams, SURVEY and CI. If in the future it is useful to have another kind of exam this could easily be added to the ExamKind class in exam/models.py. CIs should not have multiple choice questions.

##### Methods
The methods `can_develop()`, `can_distribute()`, `is_survey()`, and `is_CI()` are convenient ways to check the **stage** or **kind** attributes.

### Question
Class that represents one question within an exam.

##### Fields
* **exam** - related Exam object this question belongs to
* **is_multiple_choice** - boolean to mark if this is a multiple choice question or free response question
* concept - a [Generic Relations](https://docs.djangoproject.com/en/1.6/ref/contrib/contenttypes/#id1).  This is a generic relationship because in the early days we thought there would be different kinds of concept models. Now it's a slight inconvenience that wasn't worth changing.
    * **content_type**
    * **object_id**
    * **content_object**
* **question** - the actual question text
* **number** - used to order questions. The number is set during exam finalization at the end of the development stage.
* **image** - a field to upload images.
* **rank** - _this field is not currently used_ and should probably be removed because there will be a separate app for ranking
* **optional** - _this field is not currently used_

##### Methods
* **multiplechoiceoption_set(self)** - Returns a queryset of the MultipleChoiceOptions associated with this question, if this is a multiple choice question. If this is a free response question, returns `None`.
* **get_unique_versions(self)** - Returns a list of all unique Version objects for this question. See the section below on question versioning for details.

### FreeResponseQuestion
Subclass of Question. This is a [proxy model](https://docs.djangoproject.com/en/1.6/topics/db/models/#proxy-models), which means that there is no FreeResponseQuestion in the database; all FreeResponseQuestions are just Questions. In Python though, this is a useful separate class.

##### FreeResponseManager
This is the default manager for FreeResponseQuestion. It only queries question objects that have `is_multiple_choice=False`. When the `create` method is called, it sets `is_multiplce_choice=False`.

### MultipleChoiceQuestion
Subclass of Question. Works just like FreeResponseQuestion above, with 2 additional methods.

##### Methods
* **correct_option(self)** - Returns the option that is correct. Has the `@Property` decorator, so you can access this as if it were an attribute on the model.
* **revision_revert(self, revision)** - Revert to `revision`, reverting the MultipleChoiceQuestion and all associated MultipleChoiceOptions, deleting any options created since the old revision. See the section below on question versioning for details.

### MultipleChoiceOption
Represents one option in the set of choices for a multiple choice question.

##### Fields
* **question** - the related MultipleChoiceQuestion
* **text**
* **index** - use this field to order options. 1-based indexing.
* **is_correct** - mark this option as the correct answer. Only one answer per question should be marked as correct.
* **rank** - _this field is not currently used_ and should probably be removed because there will be a separate app for ranking

### ResponseSet
When an instructor distributes an exam, the individual exams (ExamResponse) are all connected to one ResponseSet that holds information for that distribution.

First, an instructor creates ResponseSet with course and instructor information.  Then, the instructor enters a list of email addresses and an ExamResponse is created for each email.  Each ExamResponse has a ForeignKey relationship with the ResponseSet.

* **created**
* **instructor**
* **course**
* **pre_test** - True  implies the test was given as a pre_test, and a post_test should follow. False implies the test was given as a post-test (there may not have been a pre-test).
* **exam** - ForeignKey to an Exam object

### ExamResponse
A model for distributing and saving a student's responses to an exam.  Specific responses to questions are stored in QuestionResponses.  To get a queryset of QuestionResponses associated with an ExamResponse, use self.freeresponseresponse_set or multiplechoiceresponse_set

##### Fields
* **key** - Every ExamResponse has a unique 64-digit key. Use objects.create() to create a new ExamResponse with an automatically generated key. This field is the primary_key for this model.
* **response_set** - ForeignKey to the ResponseSet this ER is associated with.
* **respondent** - Email address the ER was sent to.
* **expiration_datetime** - If the ER has expired, it should not be available for a student to access.  Expired, unsubmitted responses can be deleted by a staff user.
* **sent** - This field is set in the send() method.
* **consented_to_research** - records whether or not the student has consented to being used for research. When compiling statistics, ExamResponses should be filtered by `consented_to_research=True`. For students who have not consented, only their own instructor should be able to see their responses, and these responses should be deleted once their instructor does not need them.
* **submitted** - Date submitted.  Defaults to None, which means that this ER has not been submitted yet.  If submitted is not None, it should not be available.

### QuestionResponse
Abstract base class for *Response models.  Subclasses should define a "question" field that is a ForeignKey to a *Question model.

##### Fields
* **exam_response**
* **number** - This is the order of questions used when a student takes the test. When an ExamResponse is created, the numbers are assigned to QuestionResponses.  This field is necessary so that if an Exam has randomized questions, we can number QuestionResponses randomly while saving the order that the Questions appeared in for each ExamResponse. If the exam is not randomized, the number will match the corresponding Question number in the Exam.

### FreeResponseResponse
Records the response text to a FreeResponseQuestion.

### MultipleChoiceResponse
Records the selected MultipleChoiceOption to a MultipleChoiceQuestion.


## Question Versioning
We use [[django-reversion]] to keep track of versions of questions.  FreeResponseQuestion, MultipleChoiceQuestion, and MultipleChoiceOption are registered with reversion in admin.py. MultipleChoiceQuestions are set up to follow changes to related MultipleChoiceOptions, so versions of these models are grouped in the same revision.

#### Question.get_unique_versions()
We wrote this function because `reversion.get_unique_for_object(obj)` does not provide the behavior we want.

1. `get_unique_for_object` does not filter duplicate objects unless they are adjacent in the list `get_for_object(obj)`, which returns versions sorted by date created. So, if we are currently on a version called `B` and there is an old version `A`, the list of versions is `[B, A]`. If we revert to version `A`, we'd like to see the list of versions as `[A, B]`, but `get_unique_for_object` gives us `[A, B, A]`.
1. `get_unique_for_object` compares versions by their `serialized_data` attribute. A question's serialized data includes all of its fields, but not reverse relations (`multiplechoiceoption_set`). If a question's options have changed, we want to see that this is a new version even if the question is not changed.

`get_unique_versions()` can be called on any question object, which gives a version list as we desire it. Note that if the question is a MultipleChoiceQuestion, this list is neither a subset nor superset of the list returned by get_unique_for_object.  If the question is a FreeResponseQuestion, our list is a subset of `get_unique_for_object`.

#### MultipleChoiceQuestion.revision_revert()
Since a MultipleChoiceQuestion is tied with its related MultipleChoiceOptions, we cannot revert just the question, as we do with FreeResponseQuestions. We need to revert all objects in the revision. Normally, this is done using the revert() method in the django-reversion Revision model.

This is a re-write of `reversion.models.Revision.revert(delete=True)` to work with our
specific case of the MultipleChoiceQuestion proxy model. Using django-reversion's
revision.revert() method throws a RegistrationError ("<class 'exam.models.Question'>
has not been registered with django-reversion").
        
Django-reversion is supposed to work with proxy models (see django-reversion issue #134,
when this problem was supposedly fixed). However, Revision.revert() does not work with
our proxy model, but we were able to change one line to make it work.
        
The problem was that `version.object.__class__` is Question (not registered with
reversion, caused an error). However, `version.object_version.object.__class__` is
MultipleChoiceQuestion, which is what we want.

## Stage Transitions

An exam can be in one of 3 stages: Development, Distribution, or Closed. An exam can only move forward through these stages, e.g. once an exam is in distribution, it cannot be moved back to the development stage. The `stage` field in the exam model records its stage.

The general workflow is that an exam begins in development, and is edited until it is ready to be distributed, at which point it is **finalized** and made uneditable.  The finalized exam is distributed to students.  To make further revisions, the exam can be **copied**, essentially creating a "version 2." The new exam is further improved, usually based on results gathered from the old version. Once it is finalized, the old exam should (in most cases) be **closed** so that only the newest version is used.

### Finalization
To end the development stage of an exam, an admin will **finalize** the exam. This consists of selecting which questions to include in the finalized version and providing a question order (or deciding to randomize questions). Once the exam has been finalized, it cannot be edited again, ensuring that all distributions of this exam are identical.

### Closing
We never want to delete an exam, because we want to be able to view any data associated with old exams. An admin can **close** an exam as a way to make it completely unavailable for development or distribution--a closed exam is esentially "read-only."

Usually, there should only be one exam available for distribution at a time. When a newer exam is finalized, an admin should close older exams.

### Copying
To make further improvements to an exam that has already been finalized or closed, an admin can **copy** an exam. This creates a deep copy of the exam and its related questions. The copied exam begins in the development stage.