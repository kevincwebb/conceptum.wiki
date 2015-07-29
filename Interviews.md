# Interviews
This app allows contributors to upload interviews to the site.  Offline, contributors will conduct interviews with experts (and maybe students) and record their response.  Then, they will use the interviews app to add the interview to the website.

## Models
An interview is comprised of 2 models: an interview and many excerpts.  The interview model holds basic information about the interview.  An excerpt is related to an interview object and to a topic, and has a text field for holding the interviewee's response to the given topic.  With this structure, it is easy to view an interview and its associated excerpts, and also easy to view all excerpts about a single topic.

### InterviewGroup
* **name**
* **unlocked** - Defaults to True. There should usually only be one unlocked group - the one corresponding to the current stage of development. Once that stage is complete, this variable should be set to False. Users should not be allowed to add or edit interviews to locked groups (this is done in the Views).

InterviewGroup is how we re-use this app for multiple stages in CI development. For example, at first we will be conducting preliminary interviews. This data will be used to develop a survey. After sending out the survey, we might conduct student interviews in response to the survey, but these interviews should be separate from our group of preliminary interviews. Since we are in a later stage, the preliminary interviews should be locked - we can reference the data but not add new interviews to this group.

#### Managing Groups
Right now, staff users can create, edit, lock, and unlock groups. In the future, it may be best to hard-wire the group management, or at least provide more direction. Fixtures could be used to create default groups, or new groups could automatically be created (and old groups locked) by the Stage Manager.
### Interview
* **group**
* **interviewee**  
* **date_of_inerview**  
* **uploaded_by** - this is set in the AddForm save method  
* **date_uploaded** - models.dateField(auto_now_add=True), this is set automatically when the object is created

### Excerpt
* **interview**  
* **response**  
* Topic is a [generic relation](https://docs.djangoproject.com/en/1.6/ref/contrib/contenttypes/#generic-relations) comprised of 3 fields:
    * **concent_type** - The type of the related object, as a ContentType
    * **object_id** - The pk of the related object.
    * **content_object** - The related object. This isn't actually a column in the database, but a convenient way to access the object.

#### Filter excerpts by interview
To get a queryset of all excerpts for an Interview instance `interview`, use 

    interview.excerpt_set.all()

or

    Excerpt.objects.filter(interview=interview)

#### Filter excerpts by topic

To do a lookup by GenericForeignKey is more difficult than it would be with a regular ForeignKey.  Given a Concept instance `concept`:

    from django.contrib.contenttypes.models import ContentType

    # you can use an instance (e.g. concept) or class (e.g. Concept)
    topic_type = ContentType.objects.get_for_model(concept) 
    excerpt_list = Excerpt.objects.filter(content_type__pk=topic_type.id, object_id=topic.id)

#### Why a generic relation?
Generic relations are less convenient to use. But the advantage is that it allows us to categorize excerpts by things other than just concepts. For example, it might be useful to conduct interviews about an exam, in which case each excerpt would be related to a question, not a concept.

## Temporary Model - DummyConcept
This model exists for development purposes because the Stage 1 app was not complete. This model is used throughout the Interviews and Exam app to represent a concept. In most places, it is imported as follows

    from interviews.models import DummyConcept as Concept

So, when the actual concept model is ready, simply change this to

    from nodemanager.models import ActualConceptModel as Concept

and everything should work.

#### get_concept_list()
Similar to to DummyConcept, we are waiting on a function that will return a list of all finalized concepts. In the mean time, this function returns a list of 4 concepts, 'Concept A' through 'Concept D'. It creates them if they do not exist, or returns the existing objects.

When the final function is ready,

    from nodemanager.models import get_final_concepts_function as get_concept_list