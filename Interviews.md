# Interviews
This app allows contributors to upload interviews to the site.  Offline, contributors will conduct interviews with experts (and maybe students) and record their response.  Then, they will use the interviews app to add the interview to the website.

### Models
An interview is typically comprised of 2 models: an interview and many excerpts.  The interview holds basic information about the interview.  An excerpt has a ForeignKey to an interview object, a GenericForeignKey to some sort of "topic", and a text field for holding the interviewee's response to the given topic.  With this structure, it is easy to view an interview and its associated excerpts, and also easy to view all excerpts about a single topic.

#### Interview
* **interviewee**  
* **date_of_inerview**  
* **uploaded_by** - this is set in the AddForm save method  
* **date_uploaded** - models.dateField(auto_now_add=True), this is set automatically when the object is created

#### Excerpt
* **interview**  
* **response**  
* these three fields are for the [generic relation](https://docs.djangoproject.com/en/1.6/ref/contrib/contenttypes/#generic-relations):
    * **concent_type**  
    * **object_id**  
    * **content_object**

To get a queryset of all excerpts for an interview `interview`, use 

    interview.excerpt_set.all()

To get a specific excerpt (or a filtered queryset) is more difficult than it would be with a regular ForeignKey.  Given an interview `interview` and a topic `topic`:

    from django.contrib.contenttypes.models import ContentType

    topic_type = ContentType.objects.get_for_model(topic) # you can use an instance or class
    excerpt = Excerpt.objects.get(interview=interview,
                                  content_type__pk=topic_type.id,
                                  object_id=topic.id)