If you are an admin who is trying to make Wagtail on MyAcademy ready for users or if you are a user looking for instructions on how to work with Wagtail, then this is the right place for you.

# Creating Blog Homepage (for Admins)
If you go to `<domain-name>/blog` for the first time, you won't see any of the templates defined in the code, rather you'll see a simple text message. To change this page to our `BlogListingPage` which is supposed to be the blog's homepage, first, you have to delete the already existing homepage by going to the Pages section of the sidebar. Then, in the same _root_ section, create a child page of the type `Blog listing page`. This will be the homepage of your blog, so feel free to customize it using the rich text editor (you can't change its template though, for that you need to pay a visit to the source code!). We suggest you only add this header: "آکادمی بلاگ".

Congratulations, now your blog has a homepage reachable under `<domain-name>/blog`, where users can see all posts and be referred to their blog panels.

# Write New Posts (for Users)
Enter your blog panel by clicking on افزودن و ویرایش in homepage (you need to sign in with the same username and password of your MyAcademy account if you aren't already signed in). You can navigate through this panel by using the sidebar. Notice that you can see everyone else's posts, documents, and images. While you can't directly make changes to anyone else's posts, you can offer changes that will be reviewed by moderators. However, please don't try to change someone else's post unless you have a very good reason for it!

For writing new posts, you have to go to the Pages section of the sidebar. Then select the homepage of the blog (which must be the only choice presented there). Now you can start adding new posts by clicking on Add Child Page. **Make sure to add pages of the type `Blog detail page`. `Blog listing page` should only be used for the homepage.** After finishing with your writing, submit them for review. They will be added as soon as a moderator approves them.

Good luck and have a nice time writing :)