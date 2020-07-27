So you want to know what Wagtail is and what's it for? Look no further. In this brief tutorial, we will be going over what Wagtail is, how you can get up and running with it, and some tips and tricks to keep in mind when working with it. 

## What is Wagtail?
Wagtail is a Content Management System (CMS) which is built on top of the Django framework. Using this, you can build more easily build, maintain, and expand upon a website. 

Have you ever wondered how blogging pages work? How could they have many many pages with different layouts and images and etc. Well one way to do just that would be using a system like Wagtail. The entire premise is that once you're done coding, you can use the wagtail interface to create new pages easily and intuitively. 

## Getting up and running with Wagtail
To start using Wagtail, i highly recommend going over their 
[Your first Wagtail site](https://docs.wagtail.io/en/stable/getting_started/tutorial.html) tutorial which explains the basics of using Wagtail with a very nice simple blog project. 

## Tips and Tricks
If you are coming from a django background, then these tips and tricks might help you have an easier time when working with Wagtail. 

* When using Wagtails, you will not be working with the `views.py` file. Only the `models.py` file. 
* As you will probably have seen in the tutorial above, you will have a bunch of classes which inherit from the `Page` class. This class has a couple of functions and attributes which i highly recommend getting familiar with. These functions are `serve`, `get_context`, `get_parent`, `get_live`  and some of the attributes are `template`, `ajax_template`, ... 
    * For example, the `serve` function could be viewed as something similar to a `view` in django terms. 
* This may be niche but have a look at the [`RoutablePageMixin`](https://docs.wagtail.io/en/v2.9.3/reference/contrib/routablepage.html). It might become helpful someday. 

## Some nice recourses
In here, i've just listed a couple of nice resources and tutorials related to Wagtail. 
1. [Learning Wagtail](https://www.youtube.com/playlist?list=PLMQHMcNi6ocsS8Bfnuy_IDgJ4bHRRrvub) - A tutorial series by Coding For Everybody
2. [Documentation](https://docs.wagtail.io/en/stable/) - The official wagtail documentation
3. [Wagtail Blog](https://github.com/thelabnyc/wagtail_blog) - A WordPress-like blog app implemented in Wagtail.

And of course as always, StackOverflow is your best friend. 