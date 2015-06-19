# Using South migrations
Almost all of our apps should be using South. If you make an app that includes a model, and there is any chance that anyone will be changing that model in the future (e.g. adding, removing, or changing a field), then you should add the app to South _from the beginning_, before ever running `syncdb` on the app.


### The right way
#### Creating or pulling a new model (the first migration)
1. When you make a new model, add it to south before doing syncdb.

        $ python manage.py schemamigration appname --initial

    This migration will be called 0001_initial.py.  It will be pushed to the repository (so, only the person making the model needs to do this step).

1. After you create or pull the new model and its migration, migrate it

        $ python manage.py migrate appname

    if you ran syncdb before migrating an app the first time, you have to use --fake

        $ python manage.py migrate appname --fake

1. Now you are allowed to syncdb. (Basically, anytime you pull you should run migrate, then syncdb.  No app is managed by both, but if someone has just added a new app to south it's best to migrate first.  Otherwise that app will be syncdb'd and then you'll have to use migrate --fake for that app.)

#### Updating a model
1. If you add a new field to a model, you need to create a migration.

        $ python manage.py schemamigration appname --auto

    Again, only one person should do this and everyone will just pull the same migration

1. Now migrate

        $ python manage.py migrate appname

### Changing a model that is already in the database but not in South

You will get an error!  **OperationalError: no such column: appname_model.newfield**

#### You need to add your app to South:
1. When you set up the initial migration, you want your models to look like they did when you first sync'd them with the database. Do this before making any changes (if you've already made them, comment them out):

        $ python manage.py schemamigration appname --initial
        $ python manage.py migrate appname --fake

1. Now you can change/uncomment your models, and then run:

        $ python manage.py schemamigration appname --auto
        $ python manage.py migrate appname

1. Push your code, then everyone else only needs to run:

        $ python manage.py migrate appname

_references_  
The accepted answer here: http://stackoverflow.com/questions/9373871/django-migrate-table-forum-user-already-exists  
also you can see: http://south.readthedocs.org/en/latest/tutorial/part1.html#the-first-migration

### If migrations are bad...

(Once, our migrations were really messed up, and this was the solution. This should never happen again, but just in case here's a reference.)

This is pretty much identical to the stackoverflow 1 reference.  This will delete all of our old migrations and set us up with a fresh 0001_initial.py file that makes our database look like it does now.

One person does this

    rm -r appname/migrations
    python manage.py schemamigration appname --initial
    python manage.py migrate <app-name> 0001 --fake  --delete-ghost-migrations

Push changes to repository, then everyone else runs

    python manage.py migrate <app-name> 0001 --fake --delete-ghost-migrations

Make sure you don't add anything new between the time you last migrated everywhere else and you reset things or the new 0001 migration won't match up with the schema!

Note: Two-scoops recommends adding a note to the README file that says in which commit we deleted the migrations.

_references_  
[stackoverflow 1](http://stackoverflow.com/questions/12822584/how-to-reset-south-migrations-to-capture-the-current-state-of-my-django-models/12823039#12823039)  
[stackoverflow 2](http://stackoverflow.com/questions/4625712/whats-the-recommended-approach-to-resetting-migration-history-using-django-sout) (check out the answer by hobs)