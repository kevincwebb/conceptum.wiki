## What I'm doing

* Looking at the threadedcomments add-on for django_comments
* Developing a mockup for a comments page using <a href="www.getbootstrap.com">Bootstrap</a>.

## Development Notes

*Disclaimer: I'm not a Django authority. These tips come from bugs that I've personally encountered, and are cobbled together from whatever knowledge I obtained to solve them (mainly Google and Django source). The explanations might be wrong, and I might be recommending wrong practices. If that's the case, I'm sorry. Let me know and I'll do my best to fix them.*

##### Importing Modules, Django-style!

Normally, if we wanted to import `bar.py` from a directory `foo`, we would write `foo.bar`, which makes all the functions in `bar` callable. However, Django likes to deal in **strings**. For the purposes of Django, we should write` 'foo.bar'`. Sometimes the directory structure isn't straightforward, and the files aren't exactly where we think they are. Django manages this for us, so we can simply write the hierarchy `'foo.bar.baz.'` and forget about it.

Note that single-quoted strings are immutable (equivalent of Lisp symbols), which might make Django's string-to-module mapping a bit more intuitive. We give Django the *symbol* that represents a particular function, and it resolves it into a *path* using whatever voodoo necessary. You could also think of it like DNS.

##### URL Regex Patterns and Reverse Constructors Symmetry

*the example code assumes we are implementing dispatch functions for an exam app, so we start with /exams/*

Django uses URL patterns to trigger function calls. These patterns are defined as regular expressions with the ability to capture arguments. For the following examples, we will be browsing discussion forums fo For example:
```python
#/exam/1/discuss
url(r'^(?P<exam_id>\d+)/discuss/$',views.discuss, name='discuss'),
```
Would convert /exam/2/discuss/ into a call to `discuss` with an argument of `exam_id=2`. `discuss` lives in the `exam_app/views.py` module.

Django supports the opposite operation through `reverse()`, which turns a function and arguments into a URL by filling in a regex pattern. For example:

```python
exam_num=3
reverse('discuss', args=exam_num)
```
would construct `/exams/3/discuss`
```python
#/exam/1/discuss
url(r'^(?P<exam_id>\d+)/discuss/$',views.discuss, name='discuss'),
```
There's a potential problem lurking here. Let's say we outsource our discussion to a third-party app:
```python
#.*comments/
url(r'comments/', include('django_comments.urls')),
```


We have to be careful about what regular expressions we specify to catch certain URLs. Examine this code:
```python
url(r'^(?P<exam_id>\d+)/prob(?P<p_num>\d+)/discuss/$',views.discuss, name='discuss'),
```
Given /exams/2/prob3/discuss `discuss` with arguments `exam_id=2,p_num=3`. **This is a problem!** `discuss` only takes one argument, and the regex gave it two!

This error seems fairly straightforward, but it can get buried when we make URL dispatching modular.

##### The Lowdown on Template Loading: project/app/templates/app/dont_do_this.html

Coming Soon.