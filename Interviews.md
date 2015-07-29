# Interviews
This app allows contributors to upload interviews to the site.  Offline, contributors will conduct interviews with experts (and maybe students) and record their response.  Then, they will use the interviews app to add the interview to the website.

## Models
An interview is comprised of 2 models: an interview and many excerpts.  The interview model holds basic information about the interview.  An excerpt is related to an interview object and to a topic, and has a text field for holding the interviewee's response to the given topic.  With this structure, it is easy to view an interview and its associated excerpts, and also easy to view all excerpts about a single topic.

### InterviewGroup
* **name**
* **unlocked**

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

## Temporary Models
### DummyConcept