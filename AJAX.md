# AJAX

Our project uses AJAX at the following endpoints to dynamically update the posts, follow requests and/or the user's github activity being shown in the browser:

```
/app/home
/app/inbox
/app/author/{author_id}
```

### /app/home

The homepage is at this endpoint. It contains public posts from every local author on the server and friends posts by the user. It can also display the user's github activity through a button press. We use AJAX to reflect any updates to the posts and github activity being displayed to the user without the need to refresh the page. For instance, if a post's title changes, that change would be seen a few seconds after the change was made. The same applies for any other changes to the posts and for additions to the github activity in the stream.

### /app/inbox

The user's inbox page is at this endpoint. It displays received posts and follow requests. Hence, we use AJAX to reflect changes to the contents of the inbox. For instance, new follow requests or posts coming in.

### /app/author/{author_id}

This endpoint is for the author's profile page. It shows the author's display name and public posts. As for the previous endpoints, we use AJAX to dynamically update the displayed posts.

### Implementation

The following files contain the AJAX-related code, which relies on jQuery's [$.ajax() function](https://api.jquery.com/jquery.ajax/):

[code/socialDistribution/static/js/home.js](https://github.com/CMPUT404F21TEAM/social-distribution/blob/master/code/socialDistribution/static/js/home.js)  

[code/socialDistribution/static/js/user/inbox.js](https://github.com/CMPUT404F21TEAM/social-distribution/blob/master/code/socialDistribution/static/js/user/inbox.js)  

[code/socialDistribution/static/js/user/profile.js](https://github.com/CMPUT404F21TEAM/social-distribution/blob/master/code/socialDistribution/static/js/user/profile.js)  

We also use jQuery to update the posts by updating the part of the DOM that display the posts.

```javascript
function update() {
    console.log("Update");

    $.ajax({
        url: location.href,
        type: "GET",
        success: function (data) {
            console.log('Success');
            let new_posts = $(data).find('.author-prof-posts').html();

            // Update posts
            $('.author-prof-posts').html(new_posts);

            configEditPostModal();
            handleMarkDown();
        },
        error: function (data) {
            console.log("Error");
        }
    })
}
```