# How to set up Conceptum on your computer

1. Virtualenv is so highly recommended that it might as well be a requirement.  Install and set up virtualenvwrapper (which includes virtualenv)

        pip install virtualenvwrapper

    Then read [this](http://virtualenvwrapper.readthedocs.org/en/latest/) to finish the virtualenv setup process
    Make sure you create your virtualenv using python 2.7.  You can do that by saying
         
        virtualenv --python=/path/to/python2.7 myvirtualenv

1. Create a working directory

1. Clone the repository

        git clone https://github.com/kevincwebb/conceptum.git

    More detailed info about git [here](http://www.tangowithdjango.com/book/chapters/git.html)  (Note that this site tells you to enter your username and password into the command line when cloning, which I don't like.  You don't need to do that, though you may need to set up an [ssh key](https://github.com/settings/ssh) before you can push.)

1. Go into the top conceptum folder, and install all required packages (including Django) with one command

        pip install -r requirements/local.txt

1. Next, you will have to run a script to fix a comments bug.  In the top conceptum folder, run

        ./threadedcomments_fix.sh

1. Set up your database.  Go into the conceptum folder (/conceptum/conceptum).  First you will need to make manage.py executable.  Do this by running

        chmod a+x manage.py

    next run:

        ./manage.py syncdb

    or

        python manage.py syncdb

    It will prompt you to make a superuser account, do it.

1. Migrate apps that use migrations

        ./manage.py migrate

1. That's it! You can run the website now.

        ./manage.py runserver

Also this [article](http://www.jeffknupp.com/blog/2013/12/18/starting-a-django-16-project-the-right-way/) for reference.