# Documentation

## Overview 
---
social-distribution is a Django-based web app that allows users to share posts with others. Users can post text or images, friend other users, see their posts, like, as well as comment to their posts.

## Working Features 
---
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

## API
---
**Service address:** 

**Port:** 8000

**Hostname:** 

**Prefix:** N/A

**Username/Password for Basic Auth:** N/A