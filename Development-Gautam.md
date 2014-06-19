## What I'm doing

* Looking at the threadedcomments add-on for django_comments
* Developing a mockup for a comments page using <a href="www.getbootstrap.com">Bootstrap</a>.

## Development Notes

*Disclaimer: I'm not a Django authority. These tips come from bugs that I've personally encountered, and are cobbled together from whatever knowledge I obtained to solve them (mainly Google and Django source). The explanations might be wrong, and I might be recommending wrong practices. If that's the case, I'm sorry. Let me know and I'll do my best to fix them.*

##### Importing Modules, Django-style!

Normally, if we wanted to import `bar.py` from a directory `foo`, we would write `foo.bar`, which makes all the functions in `bar` callable. However, Django likes to deal in **strings**. For the purposes of Django, we should write` 'foo.bar'`. Sometimes the directory structure isn't straightforward, and the files aren't exactly where we think they are. Django manages this for us, so we can simply write the hierarchy `'foo.bar.baz.'` and forget about it.

Note that single-quoted strings are immutable (equivalent of Lisp symbols), which might make Django's string-to-module mapping a bit more intuitive. We give Django the *symbol* that represents a particular function, and it resolves it into a *path* using whatever voodoo necessary. You could also think of it like DNS.
***

##### URL Regex Patterns and Reverse Constructors Symmetry

*the example code assumes we are implementing dispatch functions for an exam app, so we start with /exams/*

Django uses URL patterns to trigger function calls. These patterns are defined as regular expressions with the ability to capture arguments. For example:
```python
#/exam/1/discuss
url(r'^(?P<exam_id>\d+)/display/$',views.discuss, name='discuss'),
```
Would convert /exam/2/display/ into a call to `display` with an argument of `exam_id=2`.

Django supports the opposite operation through `reverse()`, which turns a function and arguments into a URL by filling in a regex pattern. For example:

```python
...
exam_num=3
reverse('display', args=exam_num)
```
would construct `/exams/3/display`.

Let's say we decide to use a 3rd-party commenting app to implement forums for our exams:
```python
#/exams/1/discuss
url(r'^(?P<exam_id>\d+)/comments/',include('django_comments.urls'),
```
This is a potential bug! Now `django_comments` **must** pass an argument to fill `exam_id` if it wants to reverse `discuss` otherwise the operation will fail. To solve this, we have to use a different regex for comments:
```python
#/exams/1/discuss
url(r'^d+/comments/',include('django_comments.urls'),
```
Because regexes search the entire URL, we can get away with just `'r'^comments/'`. However, this is less specific, so it might pass some unexpected junk.
***

##### Template Loading

You can find the Django template loaders in `settings`.
```python
TEMPLATE_LOADERS = (
    'django.template.loaders.filesystem.Loader',
    'django.template.loaders.app_directories.Loader',
)
```
The order is important here. Django will first search through "filesystem" paths before descending into subfolders for specific apps ("app directories"). This means that it will find `/project/templates/app/index.html` before `project/app/templates/index.html`. This is useful for overriding templates, since we know where Django will search first.

The "app directories" loader searches through app subfolders **in the order they are listed in DJANGO_APPS** (in `settings`). This is potentially bug-prone, since we need to have some knowledge of the app directory structure to avoid weird bugs. For instance, I was trying to render a comment form, and Django found `project/auth/comments/templates/form.html` before `project/comment/templates/form.html`. I had no idea that `auth` had a `comments` subdirectory, but in theory I shouldn't have needed to know that, since 3rd-party apps are supposed to play nice.

My solution is to eschew the modular practice of storing templates within app directories in favor of creating a global `project/templates/` directory whose hierarchy I can dictate. It makes your project less modular, true. But based on [James Bennett's experiences](https://www.youtube.com/watch?v=A-S0tqpPga4), packaged templates are a large source of bugs and incompatibility. Perhaps it makes more sense to ship template tags and a few example templates instead.

***