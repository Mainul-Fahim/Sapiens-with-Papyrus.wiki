# Unit tests
Django comes with a test suite of its own, in the tests directory of the code base. It’s our policy to make sure all tests pass at all times.
We appreciate any and all contributions to the test suite! The Django tests all use the testing infrastructure that ships with Django for testing applications. See Writing and running tests for an explanation of how to write new tests. Testing a website can be a complex task to undertake because it is made up of several layers of logic like handling HTTP requests, form validation, and rendering templates. However, Django provides a set of tools that makes testing your web application seamless. In Django, the preferred way to write tests is to use the Python unit test module, although it is possible to use other testing frameworks.
# Overview
The Local Library currently has pages to display lists of all books and authors, detail views for Book and Author items, a page to renew BookInstances, and pages to create, update and delete Author items (and Book records too, if you completed the challenge in the forms tutorial). Even with this relatively small site, manually navigating to each page and superficially checking that everything works as expected can take several minutes. As we make changes and grow the site, the time required to manually check that everything works "properly" will only grow. If we were to continue as we are, eventually we'd be spending most of our time testing, and very little time improving our code.
# Prerequisites
Before beginning this tutorial, you’ll need the following:

* Django installed on your server with a programming environment set up. To do this, you can follow one of our How To Install the Django Web Framework and Set Up a Programming Environment tutorials.
* A Django project created with models and views. In this tutorial, we have followed the project from our Django Development tutorial series.

# How to run the tests
The easiest way to run all the tests is to use the command:

`python3 manage.py test`

This will discover all files named with the pattern test*.py under the current directory and run all tests defined using appropriate base classes (here we have a number of test files, but only /catalog/tests/test_models.py currently contains any tests.) By default the tests will individually report only on test failures, followed by a test summary.

# Step 1 — Adding a Test Suite to our Django Application
A test suite in Django is a collection of all the test cases in all the apps in your project. To make it possible for the Django testing utility to discover the test cases you have, you write the test cases in scripts whose names begin with test. In this step, you’ll create the directory structure and files for your test suite, and create an empty test case in it.

Let’s create a folder to hold all our testing scripts. First, activate the virtual environment:
`cd ~/my_blog_app`
`. env/bin/activate`

Then navigate to the blogsite app directory, the folder that contains the models.py and views.py files, and then create a new folder called tests:

`cd ~/my_blog_app/blog/blogsite`
`mkdir tests`

Next, you’ll turn this folder into a Python package, so add an __init__.py file:

`cd ~/my_blog_app/blog/blogsite/tests`
`touch __init__.py`

You’ll now add a file for testing your models and another for testing your views:

`touch test_models.py`
`touch test_views.py`

Finally, you will create an empty test case in 

`test_models.py. `

# Step 2 — Testing our Code
In this step, you will test the logic of the code written in the `models.py` file. In particular, you will be testing the save method of the Post model to ensure it creates the correct slug of a post’s title when called.

Let’s begin by looking at the code you already have in your `models.py` file for the save method of the Post model:

`cd ~/my_blog_app/blog/blogsite`
`nano models.py`

To test this, go back to `test_models.py`:

`nano test_models.py`

Then update it to the following, adding in the highlighted portions:


Save and exit `test_models.py.`

This is an example of what can be tested. The more logic you add to your project, the more there is to test. If you add more logic to the save method or create new methods for the Post model, you would want to add more tests here. You can add them to the `test_post_has_slug method` or create new test methods, but their names must begin with test.
