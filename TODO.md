#TODO List
This is a place to record the work that needs to be done.

# Big Picture

### Create a stage-manager app
* __IDEAS__
    * Ideally, this would know enough about each app to lock/unlock different functionality, but
individual apps would not know about the stage manager
    * Right now, admins manually perform certain functions that could be automated
        * for example, admins manually create new InterviewGroups. However, since the stages of interview collection follow a set page according to where we are in the development process, the creation of InterviewGroups could be automated.
        * a similar example is the creating/copying of exams in the Exam app.

### User Flow
* Issue: user flow through the site is mostly through buttons that take users to other pages, but makes it difficult for users to find the right page.
* Only the current stage should be accessible for adding/modifying data, and for Distributors.
* All collected data should be available read-only (at least to Contributors) regardless of the current stage
* Visual cleanup - things could always look better

### Error Pages
* 403 and 404 pages are not very attractive or informative.
* Redo this templates
* Use messages https://docs.djangoproject.com/en/1.6/ref/contrib/messages/ to inform the user of the cause of the error


# App-specific

### Nodemanager/CIstage1
* make sure everything works right
* make it presentable to the user
* need a way to finalize this list and make it available to other apps
    * the function `ConceptNode.get_model_choices()` in nodemanager/models.py returns a queryset of ConceptAtoms with `final_choice=True`
    * Once this is done, many other apps need to be updated to use this concept list. Currently they use a model called DummyConcept which is in interviews/models.py

### Interviews
* basic functionality is all there
* Creating, locking, and unlocking InterviewGroups is all manually done by admins, but we eventually want this process to be automated instead.
    * Automation process will likely involve using the Stage Manager, when it is available
    * Fixtures ([django docs](https://docs.djangoproject.com/en/1.6/howto/initial-data/)) are a way that specific initial groups could be provided
* Connect to the concept list produced by Stage 1 (instead of DummyConcept)


### Exam
* Data from "Closed" exams needs to be viewable.
* Statistics
* Ranking
* Connect to the concept list produced by Stage 1 (instead of DummyConcept)
* Make modular exams? 
    * Divide Exams into modules (groups of questions by high-level concept), and instructors can choose which modules are relevant to their classes. 
    * This may be useless because modular tests are difficult to statistically validate.
* Randomization:
    * Add the ability to group questions that have dependencies so that they can be treated as a single unit during randomization
* Question images:
    * resize upon uploading (in question Add or Edit view)
    * make sure they display as a nice size in TakeTestView
* Anonymizing data:
    * tests always identified by their key, not student email
    * The only exception is in DistributeView, which is only visible to the original instructor
    * Instructors need to be able to connect test to students
    * student email data needs to be deleted once the instructor doesn't need it anymore
* Student consent:
    * we already record whether or not a student gives consent to be used for research
    * we do not yet use this information to do any filtering
* optional: auto-delete expired exams. Right now, staff users have access to the CleanUpView, where they can manually delete expired exams.  [This SO post](http://stackoverflow.com/a/11789141) might be a good place to look for tips.