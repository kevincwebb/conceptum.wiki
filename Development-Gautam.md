## What I'm doing

* Wrestling with django_comments to see if it works well.
* Investigating which additional module would be best to add (for threading + maybe email notification)

## Development Notes

Use the python virtualenv wrapper to manage different Django installs that might have have different dependencies. This guy says it way better than me: http://www.jeffknupp.com/blog/2013/12/18/starting-a-django-16-project-the-right-way/
##### Importing Modules, Django-style!

Normally, if we wanted to import `bar.py` from a directory `foo`, we would write `foo.bar`, which makes all the functions in `bar` callable. However, Django likes to deal in **strings**. For the purposes of Django, we should write` 'foo.bar'`. Sometimes the directory structure isn't straightforward, and the files aren't exactly where we think they are. Django manages this for us, so we can simply write the hierarchy `'foo.bar.baz.'` and forget about it.