## Overview

social-distribution is a Django-based web app that allows users to share posts with others. Users can post text or images, friend other users, see their posts, like, as well as comment on their posts.

## User Stories
- [x] As an author I want to make public posts.
- [x] As an author I want to edit public posts.
- [x] As an author, posts I create can link to images.
- [ ]  As an author, posts I create can be images.
- [ ]  As a server admin, images can be hosted on my server.
- [x] As an author, posts I create can be private to another author
- [x] As an author, posts I create can be private to my friends
- [ ]  As an author, I can share other author’s public posts
- [ ]  As an author, I can re-share other author’s friend posts to my friends
- [x] As an author, posts I make can be in simple plain text
- [x] As an author, posts I make can be in CommonMark
- [x] As an author, I want a consistent identity per server
- [x] As a server admin, I want to host multiple authors on my server
- [ ]  As a server admin, I want to share public images with users on other servers.
- [ ]  As an author, I want to pull in my github activity to my “stream”
- [ ]  As an author, I want to post posts to my “stream”
- [x] As an author, I want to delete my own public posts.
- [x] As an author, I want to befriend local authors
- [ ]  As an author, I want to befriend remote authors
- [ ]  As an author, I want to feel safe about sharing images and posts with my friends – images shared to friends should only be visible to friends. [public images are public]
- [ ]  As an author, when someone sends me a friends only-post I want to see the likes.
- [ ]  As an author, comments on friend posts are private only to me the original author.
- [ ]  As an author, I want un-befriend local and remote authors
- [x] As an author, I want to be able to use my web-browser to manage my profile
- [x] As an author, I want to be able to use my web-browser to manage/author my posts
- [ ]  As a server admin, I want to be able add, modify, and remove authors.
- [x] As a server admin, I want to OPTIONALLY be able allow users to sign up but require my OK to finally be on my server
- [ ]  As a server admin, I don’t want to do heavy setup to get the posts of my author’s friends.
- [ ]  As a server admin, I want a restful interface for most operations
- [x] As an author, other authors cannot modify my public post
- [x] As an author, other authors cannot modify my shared to friends post.
- [x] As an author, I want to comment on posts that I can access
- [x] As an author, I want to like posts that I can access
- [ ]  As an author, my server will know about my friends
- [x] As an author, When I befriend someone it follows them, only when the other authors befriends me do I count as a real friend.
- [x] As an author, I want to know if I have friend requests.
- [x] As an author I should be able to browse the public posts of everyone
- [ ]  As a server admin, I want to be able to add nodes to share with
- [ ]  As a server admin, I want to be able to remove nodes and stop sharing with them.
- [ ]  As a server admin, I can limit nodes connecting to me via authentication.
- [ ]  As a server admin, node to node connections can be authenticated with HTTP Basic Auth
- [ ]  As a server admin, I can disable the node to node interfaces for connections that are not authenticated!
- [ ]  As an author, I want to be able to make posts that are unlisted, that are publicly shareable by URI alone (or for embedding images)

## Working Features 
### **Login**

### **Post**
* An author can make a post by clicking the "+" on the bottom right hand corner. 
* A post must include a Title, a Description, Content text, a listed selection, and a visiblity selection. It can optionally contain a Category, and Content Media (a photo).
* An author can make posts, delete posts, edit posts, like posts, and comment on posts. 

### **Comment**
* An author can leave a comment on their post post or a friend's post by clicking the comment bubble underneath a post.

### **Likes**
* An author can like their own post or a friend's post by clicking the "thumbs up" button underneath a post.

### **Post Visibility**
* Public posts has a public URL and can be seen and liked by anyone, and comments from friends.

### **Pagination**
* Posts by a certain author is paginated (ex. `/app/comment-post/1` for commenting on an author's first post)
* Currently, query options are not explicit (ex. a better URL might be `/app/comment-post?post=1`)

### **Authors**
* URL: `app/author/<author-number>`
* Lists all authors in the social network 
* Example query: `GET http://127.0.0.1:8000/app/author/1/` gets posts made by author 1 
* [Insert sample GET query]

## Non-Working Features 
---
### **Inbox**
* URL: `/app/inbox/`. Currently, inbox is empty.
* Every user or reader of the social network has an inbox that is used to view, send, and recieve friend requests.
* Inbox recieves likes and comments from Friend posts.
* Inbox recieves objects sent by friends. 

### **Public Posts**
* Friends posts can only be seen and like by friends, and comments sent back to the author.

### **Followers**
* URL: `` // gets all followers of a specific author 
* URL: `` // DELETE, PUT (add), or GET (check if follower) of an author 

### **Friend Requests**
* Sending a friend request to another author allows you to see their Friend Posts, and send comments to their inbox. 