## General Information

**Service address:**  https://social-distribution-fall2021.herokuapp.com/api/

**Port:** N/A

**Hostname:** social-distribution-fall2021.herokuapp.com

**Prefix:** api/

**Username/Password for Basic Auth:** 
- Team 08: username=team08 and password=secret08
- Team 11: username=team11 and password=secret11
- Team 16: username=team16 and password=secret16
- Team 20: username=team20 and password=secret20

**Pagination**: Append supported urls with ?page=`int`&size=`int`, with `int` > 0. (Supported by authors, posts, comments, inbox)

## Authors

#### Retrieve all author profiles

Retrieve the profile data of all authors hosted on the server.

`GET http://127.0.0.1:8000/api/authors/`

Sample Response:

```json
{
  "type": "authors",
  "items": [
    {
      "type": "author",
      "id": "http://127.0.0.1:8000/api/author/1",
      "host": "http://127.0.0.1:8000/api/",
      "displayName": "John Doe",
      "url": "http://127.0.0.1:8000/api/author/1",
      "github": "https://github.com/johndoe",
      "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
    },
    {
      "type": "author",
      "id": "http://127.0.0.1:8000/api/author/2",
      "host": "http://127.0.0.1:8000/api/",
      "displayName": "Mary Jane",
      "url": "http://127.0.0.1:8000/api/author/2",
      "github": "",
      "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
    },
    {
      "type": "author",
      "id": "http://127.0.0.1:8000/api/author/3",
      "host": "http://127.0.0.1:8000/api/",
      "displayName": "Adam Smith",
      "url": "http://127.0.0.1:8000/api/author/3",
      "github": "https://github.com/adamsmith",
      "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
    }
  ]
}
```

#### Retrieve the profile of an author

Retrieve the profile data of the author given by `author_id`.

`GET http://127.0.0.1:8000/api/author/{author_id}`

Sample Response:

```json
{
  "type": "author",
  "id": "http://127.0.0.1:8000/api/author/1",
  "host": "http://127.0.0.1:8000/api/",
  "displayName": "John Doe",
  "url": "http://127.0.0.1:8000/api/author/1",
  "github": "https://github.com/johndoe",
  "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
}
```

#### Update the profile of an author

Update the profile data of the author with the given `author_id`. This endpoint requires authentication of the author whose profile is being updated. Parameter data sent in the request should be of content type `application/x-www-form-urlencoded`.

`POST http://127.0.0.1:8000/api/author/{author_id}`

Query Parameters:
 - `author_id`: The ID of the author

Body Parameters:
 - `first_name`: The first name value to save to the author's profile
 - `last_name`: The last name value to save to the author's profile
 - `github_url`: The GitHub URL to save to the author's profile
 - `email`: The email to save to the author's profile
 - `profile_image_url`: A URL to an image to be set to the profile image for the author

## Followers

#### Retrieve a list of followers for an author

Retrieve the followers of the author with the given `author_id`.

`GET http://127.0.0.1:8000/api/author/{author_id}/followers`

Query Parameters:
 - `author_id`: The ID of the author

Sample Response:
```json
{
  "type": "followers",
  "items": [
    {
      "type": "author",
      "id": "http://127.0.0.1:8000/api/author/2",
      "host": "http://127.0.0.1:8000/api/",
      "displayName": "Mary Jane",
      "url": "http://127.0.0.1:8000/api/author/2",
      "github": "",
      "profileImage": ""
    }
  ]
}
```

#### Retrieve a follower of an author

Retrieve the author data for `foreign_author_id` if they are a follower of the author with the given id `author_id`. 

`GET http://127.0.0.1:8000/api/author/{author_id}/followers/{foreign_author_id}`

Query Parameters:
 - `author_id`: The ID of the author
 - `foreign_author_id`: A URI that identifies a remote or local author

Possible Response Codes:
 - `200 OK`: Follower was retrieved successfully
 - `404 Not Found`: `foreign_author_id` is not a follower of `author_id`

Example: Check if `http://127.0.0.1:8000/api/author/2` is a follower of `http://127.0.0.1:8000/api/author/1`

`GET http://127.0.0.1:8000/api/author/1/followers/http://127.0.0.1:8000/api/author/2`

```json
{
  "type": "author",
  "id": "http://127.0.0.1:8000/api/author/2",
  "host": "http://127.0.0.1:8000/api/",
  "displayName": "Mary Jane",
  "url": "http://127.0.0.1:8000/api/author/2",
  "github": "",
  "profileImage": ""
}
```

#### Put (remote) author as a follower of an author

Puts `foreign_author_id` as a follower of the author with the given id `author_id`.

`PUT http://127.0.0.1:8000/api/author/{author_id}/followers/{foreign_author_id}`

Query Parameters:
 - `author_id`: The ID of the author
 - `foreign_author_id`: A URI that identifies a remote or local author

Possible Response Codes:
 - `201 Created`: Follower was successfully created
 - `404 Not Found`: `foreign_author_id` is not a remote author on this server

Example: Put `http://remoteserver.com/api/author/2` as follower at `http://127.0.0.1:8000/api/author/1/followers/{foreign_author_id}`

```json
{
  "type": "author",
  "id": "http://remoteserver.com/api/author/2",
  "host": "http://remoteserver.com/api/",
  "displayName": "Mary Jane",
  "url": "http://remoteserver.com/api/author/2",
  "github": "",
  "profileImage": ""
}
```

#### Remove a follower of an author

Deletes `foreign_author_id` as a follower of the author with the given id `author_id`. 

`DELETE http://127.0.0.1:8000/api/author/{author_id}/followers/{foreign_author_id}`

Query Parameters:
 - `author_id`: The ID of the author
 - `foreign_author_id`: A URI that identifies a remote or local author

Possible Response Codes:
 - `204 No Content`: Follower was deleted successfully
 - `404 Not Found`: `foreign_author_id` is not a follower of `author_id`

## Posts

#### Retrieve public posts created by an author

Retrieve public posts created by the author given by `author_id`.

`GET http://127.0.0.1:8000/api/author/{author_id}/posts`

Query Parameters:
 - `author_id`: The ID of the author

Sample Response:
```json
{
  "type": "posts",
  "items": [
    {
      "type": "post",
      "title": "This is a post",
      "id": "http://127.0.0.1:8000/api/author/1/posts/1",
      "source": "http://127.0.0.1:8000/app/author/1/posts/",
      "origin": "http://127.0.0.1:8000/app/author/1/posts/",
      "description": "What a great post.",
      "contentType": "PL",
      "content": "The **best** of posts",
      "author": {
        "type": "author",
        "id": "http://127.0.0.1:8000/api/author/1",
        "host": "http://127.0.0.1:8000/api/",
        "displayName": "John Doe",
        "url": "http://127.0.0.1:8000/api/author/1",
        "github": "",
        "profileImage": "https://images.unsplash.com/photo-1453728013993-6d66e9c9123a?ixid=MnwxMjA3fDB8MHxzZWFyY2h8Mnx8dmlld3xlbnwwfHwwfHw%3D&ixlib=rb-1.2.1&w=1000&q=80"
      },
      "categories": [],
      "count": 0,
      "comments": "http://127.0.0.1:8000/api/author/1/posts/1/comments/",
      "commentsSrc": {
        "type": "comments",
        "page": 1,
        "size": 5,
        "post": "http://127.0.0.1:8000/api/author/1/posts/1",
        "id": "http://127.0.0.1:8000/api/author/1/posts/1/comments",
        "comments": [
          {
            "type": "comment",
            "author": {
              "type": "author",
              "id": "http://127.0.0.1:8000/api/author/2",
              "host": "http://127.0.0.1:8000/api/",
              "displayName": "Mary Jane",
              "url": "http://127.0.0.1:8000/api/author/2",
              "github": "",
              "profileImage": ""
            },
            "comment": "Can you show me how to make such a GREAT post?!?!?",
            "contentType": "text/markdown",
            "published": "2021-10-29 03:02:52.401970+00:00",
            "id": "http://127.0.0.1:8000/api/author/1/posts/1/comments/2"
          },
          {
            "type": "comment",
            "author": {
              "type": "author",
              "id": "http://127.0.0.1:8000/api/author/2",
              "host": "http://127.0.0.1:8000/api/",
              "displayName": "Mary Jane",
              "url": "http://127.0.0.1:8000/api/author/2",
              "github": "",
              "profileImage": ""
            },
            "comment": "That is so cool! I LOVE YOUR POST :D",
            "contentType": "text/markdown",
            "published": "2021-10-29 03:02:00.501296+00:00",
            "id": "http://127.0.0.1:8000/api/author/1/posts/1/comments/1"
          }
        ]
      },
      "published": "2021-10-29 02:57:44.886947+00:00",
      "visibility": "PB",
      "unlisted": false
    }
  ]
}
```
#### Retrieve a public post

Retrieve a public post created by the author given by `author_id` and with an id of `post_id`.

`GET http://127.0.0.1:8000/api/author/{author_id}/posts/{post_id}`

Query Parameters:
 - `author_id`: The ID of the author
 - `post_id`: The ID of the post

Possible Response Codes:
 - `200 OK`: Post was retrieved successfully

Sample Response:
```
{
  "type": "post",
  "title": "This is a post",
  "id": "http://127.0.0.1:8000/api/author/1/posts/1",
  "source": "http://127.0.0.1:8000/app/author/1/posts/",
  "origin": "http://127.0.0.1:8000/app/author/1/posts/",
  "description": "What a great post.",
  "contentType": "PL",
  "content": "The **best** of posts",
  "author": {
    "type": "author",
    "id": "http://127.0.0.1:8000/api/author/1",
    "host": "http://127.0.0.1:8000/api/",
    "displayName": "John Doe",
    "url": "http://127.0.0.1:8000/api/author/1",
    "github": "",
    "profileImage": "https://images.unsplash.com/photo-1453728013993-6d66e9c9123a?ixid=MnwxMjA3fDB8MHxzZWFyY2h8Mnx8dmlld3xlbnwwfHwwfHw%3D&ixlib=rb-1.2.1&w=1000&q=80"
  },
  "categories": [],
  "count": 0,
  "comments": "http://127.0.0.1:8000/api/author/1/posts/1/comments/",
  "commentsSrc": {
    "type": "comments",
    "page": 1,
    "size": 5,
    "post": "http://127.0.0.1:8000/api/author/1/posts/1",
    "id": "http://127.0.0.1:8000/api/author/1/posts/1/comments",
    "comments": [
      {
        "type": "comment",
        "author": {
          "type": "author",
          "id": "http://127.0.0.1:8000/api/author/2",
          "host": "http://127.0.0.1:8000/api/",
          "displayName": "Mary Jane",
          "url": "http://127.0.0.1:8000/api/author/2",
          "github": "",
          "profileImage": ""
        },
        "comment": "Can you show me how to make such a GREAT post?!?!?",
        "contentType": "text/markdown",
        "published": "2021-10-29 03:02:52.401970+00:00",
        "id": "http://127.0.0.1:8000/api/author/1/posts/1/comments/2"
      },
      {
        "type": "comment",
        "author": {
          "type": "author",
          "id": "http://127.0.0.1:8000/api/author/2",
          "host": "http://127.0.0.1:8000/api/",
          "displayName": "Mary Jane",
          "url": "http://127.0.0.1:8000/api/author/2",
          "github": "",
          "profileImage": ""
        },
        "comment": "That is so cool! I LOVE YOUR POST :D",
        "contentType": "text/markdown",
        "published": "2021-10-29 03:02:00.501296+00:00",
        "id": "http://127.0.0.1:8000/api/author/1/posts/1/comments/1"
      }
    ]
  },
  "published": "2021-10-29 02:57:44.886947+00:00",
  "visibility": "PB",
  "unlisted": false
}
```

#### Update a post

Update a public post created by the author given by `author_id` with an id of `post_id`. This endpoint requires local authentication.

`POST  http://127.0.0.1:8000/api/author/{author_id}/posts/{post_id}`

Query Parameters:
 - `author_id`: The ID of the author
 - `post_id`: The ID of the post

#### Delete a post

Delete public post created by the author given by `author_id` and `post_id`. This endpoint requires local authentication.

`DELETE http://127.0.0.1:8000/api/author/{author_id}/posts/{post_id}`

Query Parameters:
 - `author_id`: The ID of the author
 - `post_id`: The ID of the post

## Liked

#### Retrieve the objects liked by an author

Retrieve the list of objects liked by the author with the given `author_id`.

`GET http://127.0.0.1:8000/api/author/{author_id}/liked`

Query Parameters:
 - `author_id`: The ID of the author

Sample Response:
```json
{
  "type:": "liked",
  "items": [
    {
      "@context": "https://www.w3.org/ns/activitystreams",
      "summary": "Mary Jane Likes your post",
      "type": "like",
      "author": {
        "type": "author",
        "id": "http://127.0.0.1:8000/api/author/2",
        "host": "http://127.0.0.1:8000/api/",
        "displayName": "Mary Jane",
        "url": "http://127.0.0.1:8000/api/author/2",
        "github": "",
        "profileImage": ""
      },
      "object": "http://127.0.0.1:8000/author/1/posts/1"
    }
  ]
}
```

## Likes

#### Retrieve authors who liked a post

Retrieve the list of authors who liked the post `post_id` authored by 'author_id'.

`GET http://127.0.0.1:8000/api/author/{author_id}/posts/{post_id}/likes`

Query Parameters:
 - `author_id`: The ID of the author
 - `post_id`: The ID of the post

Sample Response:
```json
{
  "type:": "likes",
  "items": [
    {
      "type": "author",
      "id": "http://127.0.0.1:8000/api/author/2",
      "host": "http://127.0.0.1:8000/api/",
      "displayName": "Mary Jane",
      "url": "http://127.0.0.1:8000/api/author/2",
      "github": "",
      "profileImage": ""
    }
  ]
}
```
## Comments

#### Retrieve comments left on a post

Retrieve the list of comments on the post `post_id` authored by 'author_id'.

`GET http://127.0.0.1:8000/api/author/{author_id}/posts/{post_id}/comments`

Query Parameters:
 - `author_id`: The ID of the author
 - `post_id`: The ID of the post

Sample Response:
```json
{
  "type": "comments",
  "page": 1,
  "size": 5,
  "post": "http://127.0.0.1:8000/api/author/1/posts/1",
  "id": "http://127.0.0.1:8000/api/author/1/posts/1/comments",
  "comments": [
    {
      "type": "comment",
      "author": {
        "type": "author",
        "id": "http://127.0.0.1:8000/api/author/2",
        "host": "http://127.0.0.1:8000/api/",
        "displayName": "Mary Jane",
        "url": "http://127.0.0.1:8000/api/author/2",
        "github": "",
        "profileImage": ""
      },
      "comment": "Can you show me how to make such a GREAT post?!?!?",
      "contentType": "text/markdown",
      "published": "2021-10-29 03:02:52.401970+00:00",
      "id": "http://127.0.0.1:8000/api/author/1/posts/1/comments/2"
    },
    {
      "type": "comment",
      "author": {
        "type": "author",
        "id": "http://127.0.0.1:8000/api/author/2",
        "host": "http://127.0.0.1:8000/api/",
        "displayName": "Mary Jane",
        "url": "http://127.0.0.1:8000/api/author/2",
        "github": "",
        "profileImage": ""
      },
      "comment": "That is so cool! I LOVE YOUR POST :D",
      "contentType": "text/markdown",
      "published": "2021-10-29 03:02:00.501296+00:00",
      "id": "http://127.0.0.1:8000/api/author/1/posts/1/comments/1"
    }
  ]
}
```

#### Retrieve a single comment on a post

Retrieve a commentson a post `post_id` authored by `author_id` with `comment_id`.

`GET http://127.0.0.1:8000/api/author/{author_id}/posts/{post_id}/comments/{comment_id}`

Query Parameters:
 - `author_id`: The ID of the author
 - `post_id`: The ID of the post
 - `comment_id`: The ID of the comment

Sample Response:
```json
{
  "type": "comment",
  "author": {
    "type": "author",
    "id": "http://127.0.0.1:8000/api/author/1",
    "host": "http://127.0.0.1:8000/api/",
    "displayName": "8000",
    "url": "http://127.0.0.1:8000/api/author/1",
    "github": "",
    "profileImage": ""
  },
  "comment": "comment text goes here",
  "contentType": "text/markdown",
  "published": "2021-11-25 18:30:52.586316+00:00",
  "id": "http://127.0.0.1:8000/api/author/1/posts/1/comments/2"
}
```

## Inbox

#### Send an object to an authors inbox

Send an object to the inbox of the author given by `author_id`. The object can be of type `post`, `follow`, `like` or `comment` which is **case-insensitive**. A `post` object is a post to be sent to the author. A `follow` object is a friend request to be sent to the author. A `like` object is a like to be applied to one of the author's posts. A `comment` object is a comment to be added to one of the author's posts.

`POST http://127.0.0.1:8000/api/author/{author_id}/inbox`

Query Parameters:
 - `author_id`: The ID of the author

Possible Response Codes:
 - `200 OK`: The object was successfully added to the author inbox
 - `400 Bad Request`: An error occurred from a bad request. A JSON response with the error message will be sent.
 - `500 Internal Server Error`: The server encountered an unexpected condition that prevented it from fulfilling the request. 


Post objects are posts that should be shared with the author. The author expects to receive any posts (public, friend, private) created by any authors that they are following.

Sample Request of Type `post`:
```json
{
   "type":"post",
   "title":"test",
   "id":"http://127.0.0.1:8000/api/author/78dd7080-87c2-4e5e-bee7-ae0349e6840a/posts/b903b645-58f4-4e2e-9700-a6658c706a2a",
   "source":"http://127.0.0.1:8000/api/author/78dd7080-87c2-4e5e-bee7-ae0349e6840a/posts/b903b645-58f4-4e2e-9700-a6658c706a2a",
   "origin":"http://127.0.0.1:8000/api/author/78dd7080-87c2-4e5e-bee7-ae0349e6840a/posts/b903b645-58f4-4e2e-9700-a6658c706a2a",
   "description":"asdf",
   "contentType":"text/plain",
   "content":"",
   "author":{
      "type":"author",
      "id":"http://127.0.0.1:8000/api/author/78dd7080-87c2-4e5e-bee7-ae0349e6840a",
      "host":"",
      "displayName":"Jawad Hossain",
      "url":"http://127.0.0.1:8000/api/author/78dd7080-87c2-4e5e-bee7-ae0349e6840a",
      "github":"",
      "profileImage":""
   },
   "categories":[
      
   ],
   "count":0,
   "comments":"http://127.0.0.1:8000/api/author/78dd7080-87c2-4e5e-bee7-ae0349e6840a/posts/b903b645-58f4-4e2e-9700-a6658c706a2a/comments/",
   "commentsSrc":{
      "type":"comments",
      "page":1,
      "size":5,
      "post":"http://127.0.0.1:8000/api/author/78dd7080-87c2-4e5e-bee7-ae0349e6840a/posts/b903b645-58f4-4e2e-9700-a6658c706a2a",
      "id":"http://127.0.0.1:8000/api/author/78dd7080-87c2-4e5e-bee7-ae0349e6840a/posts/b903b645-58f4-4e2e-9700-a6658c706a2a/comments",
      "comments":[
         
      ]
   },
   "published":"2021-12-02T20:42:17.609106+00:00",
   "visibility":"PUBLIC",
   "unlisted":false
}
```

Follow objects represent a follow request. If accepted, the actor author will be added to the followers of the object author. This does not immediately add the actor as a follower of the object. To check the status of the follow request, use the /`api/author/{author_id}/followers/{foreign_author_id}` endpoint. To unfollow an author, send a DELETE to `/api/author/{author_id}/followers/{foreign_author_id}`

Sample Request of Type `follow`:
```json
{
  "type": "follow",      
  "summary":"Mary wants to follow John",
  "actor":{
    "type": "author",
    "id": "http://127.0.0.1:8000/api/author/2",
    "host": "http://127.0.0.1:8000/api/",
    "displayName": "Mary Jane",
    "url": "http://127.0.0.1:8000/api/author/2",
    "github": "",
    "profileImage": ""
  },
  "object":{
    "type": "author",
    "id": "http://127.0.0.1:8000/api/author/1",
    "host": "http://127.0.0.1:8000/api/",
    "displayName": "John Doe",
    "url": "http://127.0.0.1:8000/api/author/1",
    "github": "https://github.com/johndoe",
    "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
  }
}
```

Like objects are for when an author wants to like a post or a comment created by an author. If a like is received from an author for which a like was already received, it will be treated as an "unlike" and the like will be removed from the object.

Sample Request of Type `like`:
```json
{
  "@context": "https://www.w3.org/ns/activitystreams",
  "summary": "Mary Jane Likes your post",
  "type": "like",
  "author": {
    "type": "author",
    "id": "http://127.0.0.1:8000/api/author/2",
    "host": "http://127.0.0.1:8000/api/",
    "displayName": "Mary Jane",
    "url": "http://127.0.0.1:8000/api/author/2",
    "github": "",
    "profileImage": ""
  },
  "object": "http://127.0.0.1:8000/author/1/posts/1"
}
```

Comment objects are for when an author want's to comment on a post created by an author. The `"comment"` attribute contains the comment text.

Sample request of Type `comment`:
```json
{
  "@context": "https://www.w3.org/ns/activitystreams",
  "summary": "Mary Jane Commented on your post",
  "type": "comment",
  "author": {
    "type": "author",
    "id": "http://127.0.0.1:8000/api/author/2",
    "host": "http://127.0.0.1:8000/api/",
    "displayName": "Mary Jane",
    "url": "http://127.0.0.1:8000/api/author/2",
    "github": "",
    "profileImage": ""
  },
  "comment": "I enjoyed reading your post",
  "contentType": "text/plain",
  "object": "http://127.0.0.1:8000/author/1/posts/1"
}
```

#### GET an author's inbox

With authentication, get a list of posts sent to `AUTHOR_ID`

`GET http://127.0.0.1:8000/api/author/{author_id}/inbox`

Query Parameters:
 - `author_id`: The ID of the author


Sample Response:
```json
{
  "type": "inbox",
  "author": "http://127.0.0.1:8000/api/author/1",
  "page": null,
  "size": null,
  "items": [
    {
      "type": "post",
      "title": "private",
      "id": "http://127.0.0.1:8000/api/author/3/posts/3",
      "source": "http://127.0.0.1:8000/api/author/3/posts/3",
      "origin": "http://127.0.0.1:8000/api/author/3/posts/3",
      "description": "0",
      "contentType": "text/plain",
      "content": "p",
      "author": {
        "type": "author",
        "id": "http://127.0.0.1:8000/api/author/3",
        "host": "http://127.0.0.1:8000/api/",
        "displayName": "new",
        "url": "http://127.0.0.1:8000/api/author/3",
        "github": "",
        "profileImage": ""
      },
      "categories": [],
      "count": 0,
      "comments": "http://127.0.0.1:8000/api/author/3/posts/3/comments",
      "commentsSrc": [
        {
          "type": "comment",
          "author": {
            "type": "author",
            "id": "http://127.0.0.1:8000/api/author/3",
            "host": "http://127.0.0.1:8000/api/",
            "displayName": "new",
            "url": "http://127.0.0.1:8000/api/author/3",
            "github": "",
            "profileImage": ""
          },
          "comment": "eeee",
          "contentType": "text/markdown",
          "published": "2021-11-25 19:18:22.475274+00:00",
          "id": "http://127.0.0.1:8000/api/author/3/posts/3/comments/4"
        }
      ],
      "published": "2021-11-25T19:10:41.813313+00:00",
      "visibility": "FRIEND",
      "unlisted": false
    }
  ]
}
```

