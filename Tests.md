# Testing
### some good resources:  
* 2-scoops chapter 20 p.245  
* polls tutorial: https://docs.djangoproject.com/en/1.6/intro/tutorial05/  
* more detailed info: https://docs.djangoproject.com/en/1.6/topics/testing/
    * I'd recommend reading all of ["Writing and running tests"](https://docs.djangoproject.com/en/1.6/topics/testing/overview/) and the first part of ["Testing tools"](https://docs.djangoproject.com/en/1.6/topics/testing/tools/) to get familiar with the client. And keep going back to the tools document as a reference, there is a lot of info there.

### Basic setup
I'm using the SimpleTestCase class.  All you need to do is `from django.test import SimpleTestCase`, then subclass SimpleTestCase, and everything you need is included.  There are other classes for other specific things, see [tools](https://docs.djangoproject.com/en/1.6/topics/testing/tools/) (same link as above)

### Examples

A very basic view test might look like this:

    def test_login(self):
        response = self.client.get('/accounts/login/')
        self.assertEqual(response.status_code, 200)

We can also check if the login form works...

        response = self.client.post('/accounts/login/', {'login': 'test@email.com', 'password': 'password'})
        self.assertRedirects(response, '/accounts/profile/')
        self.assertEqual(self.client.session['_auth_user_id'], user.pk)

USEFUL FUNCTION: [login](https://docs.djangoproject.com/en/1.6/topics/testing/tools/#django.test.client.Client.login)

        self.client.login(email='test@email.com', password='password')

for pages that require authenticated users, a good test structure is to first try to access the page, and make sure it redirects or fails, then login and make sure the page does what it is supposed to do