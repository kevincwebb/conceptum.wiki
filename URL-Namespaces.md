# URL Namespaces

I'd highly recommend reading django's documentation on [namespaces](https://docs.djangoproject.com/en/1.6/topics/http/urls/#url-namespaces).  Also check out the Two Scoops book beginning on page 85 (in the 1.6 edition).

## Basic Idea

A pretty basic django best-practice is that it's important to name urls, i.e.

    urlpatterns = patterns('',
        url(r'^create/$', views.ExamCreateView.as_view(), name='create'),
    )

That way, we can refer to them in views and templates without knowing the full url

    reverse('create')

or    

    {% url 'create' %}

Now, if our exams app names this url 'create', and our interviews app names its own 'create' page,
we will have a conflict.  A common solution is to include the name of the app when naming the url, like 'exam_create'.  However, the better way is to use namespaces.

In your root urls.py, or wherever you include the patterns, add a namespace

    url(r'^exam/', include('exam.urls', namespace='exam')),

Now, whenever you need to reference that view, 

    reverse('exam:create')

or    

    {% url 'exam:create' %}

## How to have 2 'instances' of an app

We'll use our Exam app as an example. The design is based on these two Stack Overflow answers:

1. http://stackoverflow.com/a/13249060  
1. http://stackoverflow.com/a/25775020

The Exam app really is used twice, for surveys and for Concept Inventories. These are almost exactly the same app, but we need to keep them totally separate. When CI developers are working on surveys, they should only see surveys, and should only be redirected to parts of the site that are also about surveys. We keep our models distinct by having a `kind` field set to either SURVEY or CI.

In order to reuse all views, but keep urls separate, we use namespaces. In exam.urls.py we have

    exam_patterns = patterns('',
        # pull all urls here
    )

    urlpatterns = patterns('',
        url(r'^survey/', include(exam_patterns, app_name='exam', namespace='survey')),
        url(r'^CI/', include(exam_patterns, app_name='exam', namespace='CI_exam')),
    )

After doing a few more tricks in the views, we will have 3 ways to reverse urls:

* use `exam:create` to redirect to the create page for whichever app is current
* use `survey:create` to redirect to the survey create page (regardless of current app)
* use `CI_exam:create` to redirect to the CI create page


### CurrentAppMixin
* You can get the current namespace in a view using `request.resolver_match.namespace`.
* You can tell the `reverse()` function the current app using the `current_app` kwarg. 

Rather than having to check the namespace in every view, we created the CurrentAppMixin. If you add CurrentAppMixin to your view, you can do everything as normal and it will automatically redirect to the right namespace. The only time when you need to do anything special is when you call reverse, you need to use the `current_app` kwarg

    reverse('exam:urlname', current_app=self.current_app)

Here's an overview of the functionality that the mixin adds:

#### dispatch
sets `self.current_app = request.resolver_match.namespace` so you can use it anywhere in the view

#### get_context_data
adds `'current_app':self.current_app` to the context dictionary, so that you can use it in the template.

#### render_to_response
adds `'current_app':self.current_app` to the response_kwargs, so that the url template tag will automatically reverse to the correct namespace, if desired.


