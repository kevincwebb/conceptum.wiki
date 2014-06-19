## What I'm doing

* Looking at the threadedcomments add-on for django_comments
* Developing a mockup for a comments page using <a href="www.getbootstrap.com">Bootstrap</a>.

## Development Notes

*Disclaimer: I'm not a Django authority. These tips are based on bugs that I've dealt with, and what I've gleaned from Google and haphazard forays into the Django source. The explanations might be wrong, and I might be recommending wrong practices. If that's the case, I'm sorry. Let me know and I'll do my best to fix them.*

Use the python virtualenv wrapper to manage different Django installs that might have have different dependencies. This guy says it <a href=http://www.jeffknupp.com/blog/2013/12/18/starting-a-django-16-project-the-right-way/>way better than me.</a>

##### Importing Modules, Django-style!

Normally, if we wanted to import `bar.py` from a directory `foo`, we would write `foo.bar`, which makes all the functions in `bar` callable. However, Django likes to deal in **strings**. For the purposes of Django, we should write` 'foo.bar'`. Sometimes the directory structure isn't straightforward, and the files aren't exactly where we think they are. Django manages this for us, so we can simply write the hierarchy `'foo.bar.baz.'` and forget about it.

Note that single-quoted strings are immutable (equivalent of Lisp symbols), which might make Django's string-to-module mapping a bit more intuitive. We give Django the *symbol* that represents a particular function, and it resolves it into a *path* using whatever voodoo necessary. You could also think of it like DNS.

##### Relationship between URL dispatch regexes and URL reverse functions

Coming Soon.

##### The Lowdown on Template Loading: project/app/templates/app/dont_do_this.html

Coming Soon.