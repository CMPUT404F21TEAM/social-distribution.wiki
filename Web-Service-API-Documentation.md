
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

`GET https://social-distribution-fall2021.herokuapp.com/api/authors/`

Sample Response:

```json
{
  "type": "authors",
  "items": [
    {
      "type": "author",
      "id": "https://social-distribution-fall2021.herokuapp.com/api/author/15a5aaac-26cf-442d-a1a7-c158e7f9c5ac",
      "host": "https://social-distribution-fall2021.herokuapp.com/api/",
      "displayName": "Diego B",
      "url": "https://social-distribution-fall2021.herokuapp.com/api/author/15a5aaac-26cf-442d-a1a7-c158e7f9c5ac",
      "github": "https://github.com/johndoe",
      "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
    },
    {
      "type": "author",
      "id": "https://social-distribution-fall2021.herokuapp.com/api/author/20dc960d-84b7-4ad1-a1e1-8c14230426a0",
      "host": "https://social-distribution-fall2021.herokuapp.com/api/",
      "displayName": "Jawad Hossain",
      "url": "https://social-distribution-fall2021.herokuapp.com/api/author/20dc960d-84b7-4ad1-a1e1-8c14230426a0",
      "github": "https://github.com/JawadHossain",
      "profileImage": "https://avatars.githubusercontent.com/jawadhossain"
    }
  ]
}
```

#### Retrieve the profile of an author

Retrieve the profile data of the author given by `author_id`.

`GET https://social-distribution-fall2021.herokuapp.com/api/author/{author_id}`

Sample Response:

```json
{
  "type": "author",
  "id": "https://social-distribution-fall2021.herokuapp.com/api/author/15a5aaac-26cf-442d-a1a7-c158e7f9c5ac",
  "host": "https://social-distribution-fall2021.herokuapp.com/api/",
  "displayName": "Diego B",
  "url": "https://social-distribution-fall2021.herokuapp.com/api/author/15a5aaac-26cf-442d-a1a7-c158e7f9c5ac",
  "github": "https://github.com/johndoe",
  "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
}
```

#### Update the profile of an author

Update the profile data of the author with the given `author_id`. This endpoint requires authentication of the author whose profile is being updated. Parameter data sent in the request should be of content type `application/x-www-form-urlencoded`.

`POST https://social-distribution-fall2021.herokuapp.com/api/author/{author_id}`

Query Parameters:
 - `author_id`: The ID of the author

Body Parameters:
 - `display_name`: The author's screen name to save to the author's profile
 - `github_url`: The GitHub URL to save to the author's profile
 - `email`: The email to save to the author's profile
 - `profile_image_url`: A URL to an image to be set to the profile image for the author

## Followers

#### Retrieve a list of followers for an author

Retrieve the followers of the author with the given `author_id`.

`GET https://social-distribution-fall2021.herokuapp.com/api/author/{author_id}/followers`

Query Parameters:
 - `author_id`: The ID of the author

Sample Response:
```json
{
  "type": "followers",
  "items": [
    {
      "type": "author",
      "id": "https://social-distribution-fall2021.herokuapp.com/api/author/20dc960d-84b7-4ad1-a1e1-8c14230426a0",
      "host": "https://social-distribution-fall2021.herokuapp.com/api/",
      "displayName": "Jawad Hossain",
      "url": "https://social-distribution-fall2021.herokuapp.com/api/author/20dc960d-84b7-4ad1-a1e1-8c14230426a0",
      "github": "https://github.com/JawadHossain",
      "profileImage": "https://avatars.githubusercontent.com/jawadhossain"
    }
  ]
}
```

#### Retrieve a follower of an author

Retrieve the author data for `foreign_author_id` if they are a follower of the author with the given id `author_id`. 

`GET https://social-distribution-fall2021.herokuapp.com/api/author/{author_id}/followers/{foreign_author_id}`

Query Parameters:
 - `author_id`: The ID of the author
 - `foreign_author_id`: A URI that identifies a remote or local author

Possible Response Codes:
 - `200 OK`: Follower was retrieved successfully
 - `404 Not Found`: `foreign_author_id` is not a follower of `author_id`

Example: Check if `https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434/` is a follower of `https://i-connect.herokuapp.com/service/author/28d1c582-5eee-4b71-822a-a58e92abecb0`

`GET https://social-distribution-fall2021.herokuapp.com/api/author/28d1c582-5eee-4b71-822a-a58e92abecb0/followers/http://127.0.0.1:8000/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434`

```json
{
  "type": "author",
  "id": "https://i-connect.herokuapp.com/service/author/28d1c582-5eee-4b71-822a-a58e92abecb0",
  "host": "https://i-connect.herokuapp.com",
  "displayName": "TylerT16",
  "url": "https://i-connect.herokuapp.com/service/author/28d1c582-5eee-4b71-822a-a58e92abecb0",
  "github": "https://github.com/https://github.com/tylerelston",
  "profileImage": "https://avatars.githubusercontent.com/https://github.com/tylerelston"
}
```

#### Put (remote) author as a follower of an author

Puts `foreign_author_id` as a follower of the author with the given id `author_id`.

`PUT https://social-distribution-fall2021.herokuapp.com/api/author/{author_id}/followers/{foreign_author_id}`

Query Parameters:
 - `author_id`: The ID of the author
 - `foreign_author_id`: A URI that identifies a remote or local author

Possible Response Codes:
 - `201 Created`: Follower was successfully created
 - `404 Not Found`: `foreign_author_id` is not a remote author on this server

Example: Put `http://remoteserver.com/api/author/49402c29-5be5-4fa1-af26-4ae48da2523f` as follower at `https://social-distribution-fall2021.herokuapp.com/api/author/1/followers/{foreign_author_id}`

```json
{
  "type": "author",
  "id": "http://remoteserver.com/api/author/49402c29-5be5-4fa1-af26-4ae48da2523f",
  "host": "http://remoteserver.com/api/",
  "displayName": "Michelle Wang",
  "url": "http://remoteserver.com/api/author/49402c29-5be5-4fa1-af26-4ae48da2523f",
  "github": "",
  "profileImage": ""
}
```

#### Remove a follower of an author

Deletes `foreign_author_id` as a follower of the author with the given id `author_id`. 

`DELETE https://social-distribution-fall2021.herokuapp.com/api/author/{author_id}/followers/{foreign_author_id}`

Query Parameters:
 - `author_id`: The ID of the author
 - `foreign_author_id`: A URI that identifies a remote or local author

Possible Response Codes:
 - `204 No Content`: Follower was deleted successfully
 - `404 Not Found`: `foreign_author_id` is not a follower of `author_id`

## Posts

#### Retrieve public posts created by an author

Retrieve public posts created by the author given by `author_id`.

`GET https://social-distribution-fall2021.herokuapp.com/api/author/{author_id}/posts`

Query Parameters:
 - `author_id`: The ID of the author

Possible Response Codes:
 - `200 OK`: Author's posts returned as response
 - `404 Not Found`: author_id does not exist

Sample Response:
```json
{
  "type": "posts",
  "page": null,
  "size": null,
  "items": [
    {
      "type": "post",
      "title": "Public",
      "id": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434/posts/0702ad91-b3b1-45a4-9381-3ab6226e8b2d",
      "source": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434/posts/0702ad91-b3b1-45a4-9381-3ab6226e8b2d",
      "origin": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434/posts/0702ad91-b3b1-45a4-9381-3ab6226e8b2d",
      "description": "Test",
      "contentType": "text/plain",
      "content": "Test",
      "author": {
        "type": "author",
        "id": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434",
        "host": "https://social-distribution-fall2021.herokuapp.com/api/",
        "displayName": "Tyler Local",
        "url": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434",
        "github": "https://github.com/tylerelston",
        "profileImage": ""
      },
      "categories": [],
      "count": 0,
      "comments": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434/posts/0702ad91-b3b1-45a4-9381-3ab6226e8b2d/comments/",
      "commentsSrc": {
        "type": "comments",
        "page": 1,
        "size": 5,
        "post": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434/posts/0702ad91-b3b1-45a4-9381-3ab6226e8b2d",
        "id": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434/posts/0702ad91-b3b1-45a4-9381-3ab6226e8b2d/comments",
        "comments": [
          {
            "type": "comment",
            "author": {
              "type": "author",
              "id": "https://i-connect.herokuapp.com/service/author/21c60121-760d-4ff4-830b-0dcad04d19ac",
              "host": "https://i-connect.herokuapp.com",
              "displayName": "xi",
              "url": "https://i-connect.herokuapp.com/service/author/21c60121-760d-4ff4-830b-0dcad04d19ac",
              "github": "https://github.com/xichen1",
              "profileImage": "https://avatars.githubusercontent.com/xichen1"
            },
            "comment": "aefaef",
            "contentType": "text/markdown",
            "published": "2021-12-03 01:52:15.036468+00:00",
            "id": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434/posts/0702ad91-b3b1-45a4-9381-3ab6226e8b2d/comments/23bfa5d6-0543-404e-ba3b-127429d204ee"
          },
          {
            "type": "comment",
            "author": {
              "type": "author",
              "id": "https://i-connect.herokuapp.com/service/author/21c60121-760d-4ff4-830b-0dcad04d19ac",
              "host": "https://i-connect.herokuapp.com",
              "displayName": "xi",
              "url": "https://i-connect.herokuapp.com/service/author/21c60121-760d-4ff4-830b-0dcad04d19ac",
              "github": "https://github.com/xichen1",
              "profileImage": "https://avatars.githubusercontent.com/xichen1"
            },
            "comment": "fsf",
            "contentType": "text/markdown",
            "published": "2021-12-03 01:51:59.863397+00:00",
            "id": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434/posts/0702ad91-b3b1-45a4-9381-3ab6226e8b2d/comments/fa023827-cfdb-42e7-94ea-71a308c51013"
          },
          {
            "type": "comment",
            "author": {
              "type": "author",
              "id": "https://cmput404-vgt-socialdist.herokuapp.com/service/author/05ad8a59-4320-4e11-b78b-5004ec5a2e80",
              "host": "https://cmput404-vgt-socialdist.herokuapp.com/",
              "displayName": "Purple",
              "url": "https://cmput404-vgt-socialdist.herokuapp.com/service/author/05ad8a59-4320-4e11-b78b-5004ec5a2e80",
              "github": null,
              "profileImage": null
            },
            "comment": "Cool post",
            "contentType": "text/markdown",
            "published": "2021-12-02 21:08:33.716661+00:00",
            "id": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434/posts/0702ad91-b3b1-45a4-9381-3ab6226e8b2d/comments/35e1cbb6-6b79-4f8e-8ff3-7e9a3f581793"
          },
          {
            "type": "comment",
            "author": {
              "type": "author",
              "id": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434",
              "host": "https://social-distribution-fall2021.herokuapp.com/api/",
              "displayName": "Tyler Local",
              "url": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434",
              "github": "https://github.com/tylerelston",
              "profileImage": ""
            },
            "comment": "Hello",
            "contentType": "text/markdown",
            "published": "2021-12-02 18:47:22.548108+00:00",
            "id": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434/posts/0702ad91-b3b1-45a4-9381-3ab6226e8b2d/comments/2e5aed0a-bdb5-4cbb-8916-b99c7aac5ad5"
          },
          {
            "type": "comment",
            "author": {
              "type": "author",
              "id": "https://i-connect.herokuapp.com/service/author/28d1c582-5eee-4b71-822a-a58e92abecb0",
              "host": "https://i-connect.herokuapp.com",
              "displayName": "TylerT16",
              "url": "https://i-connect.herokuapp.com/service/author/28d1c582-5eee-4b71-822a-a58e92abecb0",
              "github": "https://github.com/https://github.com/tylerelston",
              "profileImage": "https://avatars.githubusercontent.com/https://github.com/tylerelston"
            },
            "comment": "Comment from T16",
            "contentType": "text/markdown",
            "published": "2021-12-02 18:42:09.240899+00:00",
            "id": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434/posts/0702ad91-b3b1-45a4-9381-3ab6226e8b2d/comments/488148ff-21d8-4544-9c2b-26ba8a426060"
          }
        ]
      },
      "published": "2021-12-02T18:41:29.436060+00:00",
      "visibility": "PUBLIC",
      "unlisted": false
    }
  ]
}
```
#### Retrieve a public post

Retrieve a public post created by the author given by `author_id` and with an id of `post_id`.

`GET https://social-distribution-fall2021.herokuapp.com/api/author/{author_id}/posts/{post_id}`

Query Parameters:
 - `author_id`: The ID of the author
 - `post_id`: The ID of the post

Possible Response Codes:
 - `200 OK`: Post was retrieved successfully
  - `404 Not Found`: Post does not exist

Sample Response:
```
{
  "type": "post",
  "title": "Public",
  "id": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434/posts/0702ad91-b3b1-45a4-9381-3ab6226e8b2d",
  "source": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434/posts/0702ad91-b3b1-45a4-9381-3ab6226e8b2d",
  "origin": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434/posts/0702ad91-b3b1-45a4-9381-3ab6226e8b2d",
  "description": "Test",
  "contentType": "text/plain",
  "content": "Test",
  "author": {
    "type": "author",
    "id": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434",
    "host": "https://social-distribution-fall2021.herokuapp.com/api/",
    "displayName": "Tyler Local",
    "url": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434",
    "github": "https://github.com/tylerelston",
    "profileImage": ""
  },
  "categories": [],
  "count": 0,
  "comments": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434/posts/0702ad91-b3b1-45a4-9381-3ab6226e8b2d/comments/",
  "commentsSrc": {
    "type": "comments",
    "page": 1,
    "size": 5,
    "post": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434/posts/0702ad91-b3b1-45a4-9381-3ab6226e8b2d",
    "id": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434/posts/0702ad91-b3b1-45a4-9381-3ab6226e8b2d/comments",
    "comments": [
      {
        "type": "comment",
        "author": {
          "type": "author",
          "id": "https://i-connect.herokuapp.com/service/author/21c60121-760d-4ff4-830b-0dcad04d19ac",
          "host": "https://i-connect.herokuapp.com",
          "displayName": "xi",
          "url": "https://i-connect.herokuapp.com/service/author/21c60121-760d-4ff4-830b-0dcad04d19ac",
          "github": "https://github.com/xichen1",
          "profileImage": "https://avatars.githubusercontent.com/xichen1"
        },
        "comment": "aefaef",
        "contentType": "text/markdown",
        "published": "2021-12-03 01:52:15.036468+00:00",
        "id": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434/posts/0702ad91-b3b1-45a4-9381-3ab6226e8b2d/comments/23bfa5d6-0543-404e-ba3b-127429d204ee"
      },
      {
        "type": "comment",
        "author": {
          "type": "author",
          "id": "https://i-connect.herokuapp.com/service/author/21c60121-760d-4ff4-830b-0dcad04d19ac",
          "host": "https://i-connect.herokuapp.com",
          "displayName": "xi",
          "url": "https://i-connect.herokuapp.com/service/author/21c60121-760d-4ff4-830b-0dcad04d19ac",
          "github": "https://github.com/xichen1",
          "profileImage": "https://avatars.githubusercontent.com/xichen1"
        },
        "comment": "fsf",
        "contentType": "text/markdown",
        "published": "2021-12-03 01:51:59.863397+00:00",
        "id": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434/posts/0702ad91-b3b1-45a4-9381-3ab6226e8b2d/comments/fa023827-cfdb-42e7-94ea-71a308c51013"
      },
      {
        "type": "comment",
        "author": {
          "type": "author",
          "id": "https://cmput404-vgt-socialdist.herokuapp.com/service/author/05ad8a59-4320-4e11-b78b-5004ec5a2e80",
          "host": "https://cmput404-vgt-socialdist.herokuapp.com/",
          "displayName": "Purple",
          "url": "https://cmput404-vgt-socialdist.herokuapp.com/service/author/05ad8a59-4320-4e11-b78b-5004ec5a2e80",
          "github": null,
          "profileImage": null
        },
        "comment": "Cool post",
        "contentType": "text/markdown",
        "published": "2021-12-02 21:08:33.716661+00:00",
        "id": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434/posts/0702ad91-b3b1-45a4-9381-3ab6226e8b2d/comments/35e1cbb6-6b79-4f8e-8ff3-7e9a3f581793"
      },
      {
        "type": "comment",
        "author": {
          "type": "author",
          "id": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434",
          "host": "https://social-distribution-fall2021.herokuapp.com/api/",
          "displayName": "Tyler Local",
          "url": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434",
          "github": "https://github.com/tylerelston",
          "profileImage": ""
        },
        "comment": "Hello",
        "contentType": "text/markdown",
        "published": "2021-12-02 18:47:22.548108+00:00",
        "id": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434/posts/0702ad91-b3b1-45a4-9381-3ab6226e8b2d/comments/2e5aed0a-bdb5-4cbb-8916-b99c7aac5ad5"
      },
      {
        "type": "comment",
        "author": {
          "type": "author",
          "id": "https://i-connect.herokuapp.com/service/author/28d1c582-5eee-4b71-822a-a58e92abecb0",
          "host": "https://i-connect.herokuapp.com",
          "displayName": "TylerT16",
          "url": "https://i-connect.herokuapp.com/service/author/28d1c582-5eee-4b71-822a-a58e92abecb0",
          "github": "https://github.com/https://github.com/tylerelston",
          "profileImage": "https://avatars.githubusercontent.com/https://github.com/tylerelston"
        },
        "comment": "Comment from T16",
        "contentType": "text/markdown",
        "published": "2021-12-02 18:42:09.240899+00:00",
        "id": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434/posts/0702ad91-b3b1-45a4-9381-3ab6226e8b2d/comments/488148ff-21d8-4544-9c2b-26ba8a426060"
      }
    ]
  },
  "published": "2021-12-02T18:41:29.436060+00:00",
  "visibility": "PUBLIC",
  "unlisted": false
}
```

#### Update a post

Update a public post created by the author given by `author_id` with an id of `post_id`. This endpoint requires local authentication.

`POST  https://social-distribution-fall2021.herokuapp.com/api/author/{author_id}/posts/{post_id}`

Query Parameters:
 - `author_id`: The ID of the author
 - `post_id`: The ID of the post

#### Delete a post

Delete public post created by the author given by `author_id` and `post_id`. This endpoint requires local authentication.

`DELETE https://social-distribution-fall2021.herokuapp.com/api/author/{author_id}/posts/{post_id}`

Query Parameters:
 - `author_id`: The ID of the author
 - `post_id`: The ID of the post

## Liked

#### Retrieve the objects liked by an author

Retrieve the list of objects liked by the author with the given `author_id`.

`GET https://social-distribution-fall2021.herokuapp.com/api/author/{author_id}/liked`

Query Parameters:
 - `author_id`: The ID of the author

Possible Response Codes:
 - `200 OK`: Liked was retrieved successfully
  - `404 Not Found`: author_id does not exist

Sample Response:
```json
{
  "type": "liked",
  "items": [
    {
      "@context": "https://www.w3.org/ns/activitystreams",
      "summary": "Tyler Local Likes your comment",
      "type": "Like",
      "author": {
        "type": "author",
        "id": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434",
        "host": "https://social-distribution-fall2021.herokuapp.com/api/",
        "displayName": "Tyler Local",
        "url": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434",
        "github": "https://github.com/tylerelston",
        "profileImage": ""
      },
      "object": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434/posts/0702ad91-b3b1-45a4-9381-3ab6226e8b2d/comments/488148ff-21d8-4544-9c2b-26ba8a426060"
    }
  ]
}
```

## Likes

#### Retrieve authors who liked a post

Retrieve the list of authors who liked the post `post_id` authored by 'author_id'.

`GET https://social-distribution-fall2021.herokuapp.com/api/author/{author_id}/posts/{post_id}/likes`

Query Parameters:
 - `author_id`: The ID of the author
 - `post_id`: The ID of the post

Possible Response Codes:
 - `200 OK`: Likes was retrieved successfully
  - `404 Not Found`: author_id or post_id does not exist

Sample Response:
```json
{
  "type": "likes",
  "items": [
    {
      "@context": "https://www.w3.org/ns/activitystreams",
      "summary": "TylerT16 Likes your post",
      "type": "Like",
      "author": {
        "type": "author",
        "id": "https://i-connect.herokuapp.com/service/author/28d1c582-5eee-4b71-822a-a58e92abecb0",
        "host": "https://i-connect.herokuapp.com",
        "displayName": "TylerT16",
        "url": "https://i-connect.herokuapp.com/service/author/28d1c582-5eee-4b71-822a-a58e92abecb0",
        "github": "https://github.com/https://github.com/tylerelston",
        "profileImage": "https://avatars.githubusercontent.com/https://github.com/tylerelston"
      },
      "object": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434/posts/0702ad91-b3b1-45a4-9381-3ab6226e8b2d"
    }
  ]
}
```
## Comments

#### Retrieve comments left on a post

Retrieve the list of comments on the post `post_id` authored by 'author_id'.

`GET https://social-distribution-fall2021.herokuapp.com/api/author/{author_id}/posts/{post_id}/comments`

Query Parameters:
 - `author_id`: The ID of the author
 - `post_id`: The ID of the post

Possible Response Codes:
 - `200 OK`: Likes was retrieved successfully
  - `404 Not Found`: author_id or post_id does not exist

Sample Response:
```json
{
  "type": "comments",
  "page": null,
  "size": null,
  "post": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434/posts/0702ad91-b3b1-45a4-9381-3ab6226e8b2d",
  "id": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434/posts/0702ad91-b3b1-45a4-9381-3ab6226e8b2d/comments",
  "comments": [
    {
      "type": "comment",
      "author": {
        "type": "author",
        "id": "https://i-connect.herokuapp.com/service/author/21c60121-760d-4ff4-830b-0dcad04d19ac",
        "host": "https://i-connect.herokuapp.com",
        "displayName": "xi",
        "url": "https://i-connect.herokuapp.com/service/author/21c60121-760d-4ff4-830b-0dcad04d19ac",
        "github": "https://github.com/xichen1",
        "profileImage": "https://avatars.githubusercontent.com/xichen1"
      },
      "comment": "aefaef",
      "contentType": "text/markdown",
      "published": "2021-12-03 01:52:15.036468+00:00",
      "id": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434/posts/0702ad91-b3b1-45a4-9381-3ab6226e8b2d/comments/23bfa5d6-0543-404e-ba3b-127429d204ee"
    },
    {
      "type": "comment",
      "author": {
        "type": "author",
        "id": "https://i-connect.herokuapp.com/service/author/21c60121-760d-4ff4-830b-0dcad04d19ac",
        "host": "https://i-connect.herokuapp.com",
        "displayName": "xi",
        "url": "https://i-connect.herokuapp.com/service/author/21c60121-760d-4ff4-830b-0dcad04d19ac",
        "github": "https://github.com/xichen1",
        "profileImage": "https://avatars.githubusercontent.com/xichen1"
      },
      "comment": "fsf",
      "contentType": "text/markdown",
      "published": "2021-12-03 01:51:59.863397+00:00",
      "id": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434/posts/0702ad91-b3b1-45a4-9381-3ab6226e8b2d/comments/fa023827-cfdb-42e7-94ea-71a308c51013"
    },
    {
      "type": "comment",
      "author": {
        "type": "author",
        "id": "https://cmput404-vgt-socialdist.herokuapp.com/service/author/05ad8a59-4320-4e11-b78b-5004ec5a2e80",
        "host": "https://cmput404-vgt-socialdist.herokuapp.com/",
        "displayName": "Purple",
        "url": "https://cmput404-vgt-socialdist.herokuapp.com/service/author/05ad8a59-4320-4e11-b78b-5004ec5a2e80",
        "github": null,
        "profileImage": null
      },
      "comment": "Cool post",
      "contentType": "text/markdown",
      "published": "2021-12-02 21:08:33.716661+00:00",
      "id": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434/posts/0702ad91-b3b1-45a4-9381-3ab6226e8b2d/comments/35e1cbb6-6b79-4f8e-8ff3-7e9a3f581793"
    },
    {
      "type": "comment",
      "author": {
        "type": "author",
        "id": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434",
        "host": "https://social-distribution-fall2021.herokuapp.com/api/",
        "displayName": "Tyler Local",
        "url": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434",
        "github": "https://github.com/tylerelston",
        "profileImage": ""
      },
      "comment": "Hello",
      "contentType": "text/markdown",
      "published": "2021-12-02 18:47:22.548108+00:00",
      "id": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434/posts/0702ad91-b3b1-45a4-9381-3ab6226e8b2d/comments/2e5aed0a-bdb5-4cbb-8916-b99c7aac5ad5"
    },
    {
      "type": "comment",
      "author": {
        "type": "author",
        "id": "https://i-connect.herokuapp.com/service/author/28d1c582-5eee-4b71-822a-a58e92abecb0",
        "host": "https://i-connect.herokuapp.com",
        "displayName": "TylerT16",
        "url": "https://i-connect.herokuapp.com/service/author/28d1c582-5eee-4b71-822a-a58e92abecb0",
        "github": "https://github.com/https://github.com/tylerelston",
        "profileImage": "https://avatars.githubusercontent.com/https://github.com/tylerelston"
      },
      "comment": "Comment from T16",
      "contentType": "text/markdown",
      "published": "2021-12-02 18:42:09.240899+00:00",
      "id": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434/posts/0702ad91-b3b1-45a4-9381-3ab6226e8b2d/comments/488148ff-21d8-4544-9c2b-26ba8a426060"
    }
  ]
}
```

#### Retrieve a single comment on a post

Retrieve a commentson a post `post_id` authored by `author_id` with `comment_id`.

`GET https://social-distribution-fall2021.herokuapp.com/api/author/{author_id}/posts/{post_id}/comments/{comment_id}`

Query Parameters:
 - `author_id`: The ID of the author
 - `post_id`: The ID of the post
 - `comment_id`: The ID of the comment

Possible Response Codes:
 - `200 OK`: Likes was retrieved successfully
  - `404 Not Found`: author_id or post_id or comment_id does not exist


Sample Response:
```json
{
  "type": "comment",
  "author": {
    "type": "author",
    "id": "https://i-connect.herokuapp.com/service/author/28d1c582-5eee-4b71-822a-a58e92abecb0",
    "host": "https://i-connect.herokuapp.com",
    "displayName": "TylerT16",
    "url": "https://i-connect.herokuapp.com/service/author/28d1c582-5eee-4b71-822a-a58e92abecb0",
    "github": "https://github.com/https://github.com/tylerelston",
    "profileImage": "https://avatars.githubusercontent.com/https://github.com/tylerelston"
  },
  "comment": "Comment from T16",
  "contentType": "text/markdown",
  "published": "2021-12-02 18:42:09.240899+00:00",
  "id": "https://social-distribution-fall2021.herokuapp.com/api/author/12c4f0c5-9d18-45a4-8cb5-aa62496ca434/posts/0702ad91-b3b1-45a4-9381-3ab6226e8b2d/comments/488148ff-21d8-4544-9c2b-26ba8a426060"
}
```

## Inbox

#### Send an object to an authors inbox

Send an object to the inbox of the author given by `author_id`. The object can be of type `post`, `follow`, `like` or `comment` which is **case-insensitive**. A `post` object is a post to be sent to the author. A `follow` object is a friend request to be sent to the author. A `like` object is a like to be applied to one of the author's posts. A `comment` object is a comment to be added to one of the author's posts.

`POST https://social-distribution-fall2021.herokuapp.com/api/author/{author_id}/inbox`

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
   "id":"https://social-distribution-fall2021.herokuapp.com/api/author/78dd7080-87c2-4e5e-bee7-ae0349e6840a/posts/b903b645-58f4-4e2e-9700-a6658c706a2a",
   "source":"https://social-distribution-fall2021.herokuapp.com/api/author/78dd7080-87c2-4e5e-bee7-ae0349e6840a/posts/b903b645-58f4-4e2e-9700-a6658c706a2a",
   "origin":"https://social-distribution-fall2021.herokuapp.com/api/author/78dd7080-87c2-4e5e-bee7-ae0349e6840a/posts/b903b645-58f4-4e2e-9700-a6658c706a2a",
   "description":"asdf",
   "contentType":"text/plain",
   "content":"",
   "author":{
      "type":"author",
      "id":"https://social-distribution-fall2021.herokuapp.com/api/author/78dd7080-87c2-4e5e-bee7-ae0349e6840a",
      "host":"",
      "displayName":"Jawad Hossain",
      "url":"https://social-distribution-fall2021.herokuapp.com/api/author/78dd7080-87c2-4e5e-bee7-ae0349e6840a",
      "github":"",
      "profileImage":""
   },
   "categories":[
      
   ],
   "count":0,
   "comments":"https://social-distribution-fall2021.herokuapp.com/api/author/78dd7080-87c2-4e5e-bee7-ae0349e6840a/posts/b903b645-58f4-4e2e-9700-a6658c706a2a/comments/",
   "commentsSrc":{
      "type":"comments",
      "page":1,
      "size":5,
      "post":"https://social-distribution-fall2021.herokuapp.com/api/author/78dd7080-87c2-4e5e-bee7-ae0349e6840a/posts/b903b645-58f4-4e2e-9700-a6658c706a2a",
      "id":"https://social-distribution-fall2021.herokuapp.com/api/author/78dd7080-87c2-4e5e-bee7-ae0349e6840a/posts/b903b645-58f4-4e2e-9700-a6658c706a2a/comments",
      "comments":[
         
      ]
   },
   "published":"2021-12-02T20:42:17.609106+00:00",
   "visibility":"PUBLIC",
   "unlisted":false
}
```

Follow objects represent a follow request. If accepted, the actor author will be added to the followers of the object author. This does not immediately add the actor as a follower of the object. To check the status of the follow request, use the `/api/author/{author_id}/followers/{foreign_author_id}` endpoint. To unfollow an author, send a DELETE to `/api/author/{author_id}/followers/{foreign_author_id}`

Sample Request of Type `follow`:
```json
{
  "type": "follow",      
  "summary":"Mary wants to follow John",
  "actor":{
    "type": "author",
    "id": "https://social-distribution-fall2021.herokuapp.com/api/author/49402c29-5be5-4fa1-af26-4ae48da2523f",
    "host": "http://127.0.0.1:8000/api/",
    "displayName": "Mary Jane",
    "url": "http://127.0.0.1:8000/api/author/49402c29-5be5-4fa1-af26-4ae48da2523f",
    "github": "",
    "profileImage": ""
  },
  "object":{
    "type": "author",
    "id": "https://social-distribution-fall2021.herokuapp.com/api/author/20dc960d-84b7-4ad1-a1e1-8c14230426a0",
    "host": "https://social-distribution-fall2021.herokuapp.com/api/",
    "displayName": "John Doe",
    "url": "https://social-distribution-fall2021.herokuapp.com/api/author/20dc960d-84b7-4ad1-a1e1-8c14230426a0",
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
    "id": "https://social-distribution-fall2021.herokuapp.com/api/author/49402c29-5be5-4fa1-af26-4ae48da2523f",
    "host": "https://social-distribution-fall2021.herokuapp.com/api/author/49402c29-5be5-4fa1-af26-4ae48da2523f",
    "displayName": "Mary Jane",
",
    "github": "",
    "profileImage": ""
  },
  "object": "https://social-distribution-fall2021.herokuapp.com/api/author/20dc960d-84b7-4ad1-a1e1-8c14230426a0/posts/e39667e7-c2b1-4db4-96b4-59597269215a"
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
    "id": "https://social-distribution-fall2021.herokuapp.com/api/author/49402c29-5be5-4fa1-af26-4ae48da2523f",
    "host": "https://social-distribution-fall2021.herokuapp.com/api/",
    "displayName": "Mary Jane",
    "url": "https://social-distribution-fall2021.herokuapp.com/api/author/49402c29-5be5-4fa1-af26-4ae48da2523f",
    "github": "",
    "profileImage": ""
  },
  "comment": "I enjoyed reading your post",
  "contentType": "text/plain",
  "object": "https://social-distribution-fall2021.herokuapp.com/api/author/20dc960d-84b7-4ad1-a1e1-8c14230426a0/posts/e39667e7-c2b1-4db4-96b4-59597269215a"
}
```

#### GET an author's inbox

With authentication, get a list of posts sent to `AUTHOR_ID`

`GET https://social-distribution-fall2021.herokuapp.com/api/author/{author_id}/inbox`

Query Parameters:
 - `author_id`: The ID of the author


Sample Response:
```json
{
  "type": "inbox",
  "author": "https://social-distribution-fall2021.herokuapp.com/api/author/20dc960d-84b7-4ad1-a1e1-8c14230426a0",
  "page": null,
  "size": null,
  "items": [
    {
      "type": "post",
      "title": "private",
      "id": "https://social-distribution-fall2021.herokuapp.com/api/author/bf9a8d0c-0118-49cb-a3af-104111255657/posts/28c61a6c-8db5-4ad7-b926-4d1307291a5a/",
      "source": "https://social-distribution-fall2021.herokuapp.com/api/author/bf9a8d0c-0118-49cb-a3af-104111255657/posts/28c61a6c-8db5-4ad7-b926-4d1307291a5a/",
      "origin": "https://social-distribution-fall2021.herokuapp.com/api/author/bf9a8d0c-0118-49cb-a3af-104111255657/posts/28c61a6c-8db5-4ad7-b926-4d1307291a5a/",
      "description": "0",
      "contentType": "text/plain",
      "content": "p",
      "author": {
        "type": "author",
        "id": "https://social-distribution-fall2021.herokuapp.com/api/author/bf9a8d0c-0118-49cb-a3af-104111255657",
        "host": "https://social-distribution-fall2021.herokuapp.com/api/author/",
        "displayName": "new",
        "url": "https://social-distribution-fall2021.herokuapp.com/api/author/bf9a8d0c-0118-49cb-a3af-104111255657",
        "github": "",
        "profileImage": ""
      },
      "categories": [],
      "count": 0,
      "comments": "https://social-distribution-fall2021.herokuapp.com/api/author/bf9a8d0c-0118-49cb-a3af-104111255657/posts/28c61a6c-8db5-4ad7-b926-4d1307291a5a/comments",
      "commentsSrc": [
        {
          "type": "comment",
          "author": {
            "type": "author",
            "id": "https://social-distribution-fall2021.herokuapp.com/api/author/bf9a8d0c-0118-49cb-a3af-104111255657",
            "host": "https://social-distribution-fall2021.herokuapp.com/api/author/",
            "displayName": "new",
            "url": "https://social-distribution-fall2021.herokuapp.com/api/author/bf9a8d0c-0118-49cb-a3af-104111255657",
            "github": "",
            "profileImage": ""
          },
          "comment": "Beautiful! Let's plan a trip there!",
          "contentType": "text/markdown",
          "published": "2021-11-25 19:18:22.475274+00:00",
          "id": "https://social-distribution-fall2021.herokuapp.com/api/author/bf9a8d0c-0118-49cb-a3af-104111255657/posts/28c61a6c-8db5-4ad7-b926-4d1307291a5a/comments/8f9385c2-7bf8-4294-883e-3b01aeaa3337/"
        }
      ],
      "published": "2021-11-25T19:10:41.813313+00:00",
      "visibility": "FRIEND",
      "unlisted": false
    }
  ]
}
```

#### Delete an inbox post

Delete inbox post created by the author and sent to a second author given `author_id`. This endpoint requires local authentication.

`DELETE https://social-distribution-fall2021.herokuapp.com/api/author/{author_id}/inbox`

Query Parameters:
 - `author_id`: The ID of the second author, whom the inbox post was sent to.

Possible Response Codes:
 - `204 No Content`: Inbox post was deleted successfully
 - `404 Not Found`: `author_id` is not found among the current author's sent inbox posts.