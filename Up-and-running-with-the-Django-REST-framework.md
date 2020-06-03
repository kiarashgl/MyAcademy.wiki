So you wanna grab data from your database using Django's REST framework but have no idea where to start?  
**You've come to the right place**. 

In this small tutorial, i will walk you through the basic steps for installing, configuring, and setting up a basic APIView using Django's REST framework. 

## Requirements

For this you have to have Django (obviously), Bootstrap, and jQuery ready to go in your project. Also not that your version of jQuery must include Ajax (some slim versions don't have this) since that is what we will be using. For this demo, we've included the following scripts in our HTML file. 

```html
<script src="https://code.jquery.com/jquery-3.5.1.min.js"
        integrity="sha256-9/aliU8dGd2tb6OSsuzixeV4y/faTqgFtohetphbbj0="
	crossorigin="anonymous"></script>
<script src="https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/js/bootstrap.min.js"
	integrity="sha384-JjSmVgyd0p3pXB1rRibZUAYoIIy6OrQ6VrjIEaFf/nJGzIxFDsf4x0xIM+B07jRM"
	crossorigin="anonymous"></script>
``` 

## Installation

In order to install the Django REST framework run these commands:

```bash
pip install djangorestframework
pip install markdown 
pip install django-filter
```

After these have successfully installed, you must include the `rest_framework` in your INSTALLED_APPS like so:

```python
INSTALLED_APPS = [
    ...
    'rest_framework',
]
```

And that's the bare necessities you will need to start using the Django REST framework. 

## Demo

Now that you have installed the rest framework in your project, we can start using it right away. For this, we will write a simple APIView which returns a dictionary when accessed.

First go to the `view.py` file. Then add in these lines:

```python
from rest_framework.views import APIView
from rest_framework.response import Response

class SampleView(APIView):
    authentication_classes = []
    permission_classes = []

    def get(self, request, format=None):
        data = {
            "turtles": 10,
            "whales": 13,
            "fish": 5,
            "dolphins": 1
        }

        return Response(data)
```

Now that's this is all setup, go to your `urls.py` file and enter the following line to your urlpatterns:

```python
from . import views

urlpatterns = [
    ...
    path('api/example', views.SampleView.as_view())
]
```

Now if you go to the `..../api/example` url, you will see a page which has **Django REST framework** at the top and you will also see the dictionary we passed in our view. Awesome!

Now the only thing left is to fetch this data in our webpage. To do this, we just have to send a GET request to this url using jQuery in our webpage. To do this you can simply add this to your HTML file:

```javascript
<script>
$.ajax({
    method: "GET",
    url: '/api/example',
    success: function (data) {
        console.log(data);
    },
    error: function (error_data) {
        console.log("error");
        console.log(error_data);
    }
});
</script>
```

With this, if you go into your Inspector, you will see that the dictionary we have used in our views.py file will have appeared. Now you can use those values however you want in your webpage. One example for this is getting user information from the REST framework and using it to build a user profile page. 

Congratulations!!!  
You have successfully created your first Django rest APIView. For more in-depth information and tutorials, visit their official page: 
[Django REST framework](https://www.django-rest-framework.org/)

