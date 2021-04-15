

# API Documentation

For all below endpoints, the response codes listed are indicative of success. Every endpoint will 404 if the resource is not found, otherwise 401 if it requires authentication but none was given, or 400 for a badly formed request. 

JSON for Author, Follow, Post, Like, Comment objects referred to in the documentation can be found in the [Models section](#models).

Authentication details to connect with other nodes can be found in the [Connection section](#connection).

## Connection
In order to connect to our servers and use our endpoints, we require Basic Auth to be sent along with requests to our cross-server endpoints (following, commenting, etc). This helps limit connections to only servers that we are okay with.
 
This requires that a User is created in our database, and those credentials are used to authenticate each request to our endpoints. 

Similarly, for us to properly connect and authenticate with other servers, we require that a User is created in the other server and that those credentials are inserted into our database via a Node in the admin dashboard, which tell us the host and credentials to authenticate with when performing requests.

Here is an example of a Node for connection to another server
```javascript
{
    "host":"https://example_heroku_server.com/",
    "username":"username",
    "password":"password"
}
```

To disable a server from accessing your endpoints, simply delete the User object/credentials previously created for them.

## Author

**URL: ://api/author/{AUTHOR_ID}/** 


*   **GET** Author object representing AUTHOR
    *   Request: No body
    *   Response: 200 OK, an Author

*   **POST** modify details of AUTHOR
    *   Request: **displayName**, **github** 
    *   ```javascript
        {
            "displayName": "John Doe",
            "github": "https://github.com/johndoe" 
        }   
        ```
    *   Response: 200 OK, no body.

    Explanation for fields NOT sent in request:


    **type**, **id**, **host**, **url** are all constant once created.


## Followers

**URL: ://api/author/{AUTHOR_ID}/followers/**



*   **GET** a list of followers for AUTHOR
    *   Request: No body
    *   Response: 200 OK, List of Authors

**URL: ://api/author/{AUTHOR_ID}/followers/{FOREIGN_AUTHOR_ID}/**
* Requires basic authentication with credentials of a user from our database


*   **GET** check if FOREIGN_AUTHOR is following AUTHOR
    *   Request: No body
    *   Response: 200 OK, Author
*   **PUT** add FOREIGN_AUTHOR as a follower of AUTHOR
    *   Request: a Follow object.
    *   Response: 201 Created, Follow.
*   **DELETE** FOREIGN_AUTHOR from being a follower of AUTHOR
    *   Request: No body
    *   Response: 204 No Content, no body.

## Post

**URL: ://api/author/{AUTHOR_ID}/posts/{POST_ID}/**
* Requires basic authentication with credentials of a user from our database

*   **GET** return the POST
    *   Request: No body
    *   Response: 200 OK, Post
*   **POST** update the POST
    *   Request: **title, description, contentType, content, categories, visibility, unlisted**
    *   ```javascript
        {
            "title": "I am a Post",
            "description": "I am an example",
            "contentType": "text/plain",
            "content": "Hello, I am an example post",
            "categories": ["Post", "Example"],
            "visibility": "PUBLIC",
            "unlisted": false
        }   
        ```
    *   Response: 200 OK, no body.

	#### Explanation for fields NOT sent in request:

    **type** is hardcoded in the backend.

    **author** is not needed, ID is in the url, and this will be a foreign key of the POST.

    **source**, **origin** cannot change. 

    **count** the number of comments in the post is something the server will send us.

    **size** (page size) is something that should be sent as a url parameter

    **comments** page/list is not something the post author can change

    **published** timestamp is constant after post created 



*   **DELETE** delete the POST
    *   Request: No body
    *   Response: 204 No Content, no body.
*   **PUT** create a POST (with the POST_ID given in the URL).
    *   Request: **title, description, contentType, content, categories, visibility, unlisted**
    * ```javascript
        {
            "title": "I am a Post",
            "description": "I am an example",
            "contentType": "text/plain",
            "content": "Hello, I am an example post",
            "categories": ["Post", "Example"],
            "visibility": "PUBLIC",
            "unlisted": false
        }   
        ```
    *   Response: 201 Created, Post.

	#### Explanation for fields NOT sent in request:
    
	Exact same explanations as above POST for **type, author, source, origin, count, size, comments**.

    **id** is sent, but in the URL rather than the request body.

    **published** will be generated on server side upon creation

    **URL ://api/author/{AUTHOR_ID}/posts/**
* Requires basic authentication with credentials of a user from our database


*   **GET** list of recent posts by AUTHOR
    *   Request: No body
    *   Response: 200 OK, list of Posts
*   **POST** a new post but generate a post_id
    *   Request: **title**, **description**, **contentType**, **content**, **categories**, **visibility**, **unlisted**
    *   ```javascript
        {
            "title": "I am a Post",
            "description": "I am an example",
            "contentType": "text/plain",
            "content": "Hello, I am an example post",
            "categories": ["Post", "Example"],
            "visibility": "PUBLIC",
            "unlisted": false
        }   
        ```
    *   Response: 201 Created, Post.

	#### Explanation for fields NOT sent in request:

	Exact same explanations as above PUT for **type, author, source, origin, count, size, comments, published**.

	**id** is generated server side.

	

## Comments

**URL: ://api/author/{AUTHOR_ID}/posts/{POST_ID}/comments/**
* Requires basic authentication with credentials of a user from our database


*   **GET** comments for POST (the POST was made by AUTHOR)
    *   Comments are paginated. The following query parameters can be added to query comments
        *   page: page number for comments. default is 1
        *   size: number of comments on each page. default is 5
    *   Request: No body
    *   Response: 200 OK, count of total comments and list of Comments
        * 204 NO CONTENT if no comments exist on the page
*   **POST** a new comment to POST
    *   Request: author (Author object), comment
    *   ```javascript
        {
            "author": {     
                "id":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
                "host":"http://127.0.0.1:5454/",
                "displayName":"Lara Croft", 
                "url":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
                "github": "http://github.com/laracroft"
            },
            "comment": "I am a comment"
        }   
        ```
    *   Response: 201 CREATED, Comment.

	#### Explanation for fields NOT sent in request:

	**type** is hardcoded in the backend.

	**published** will be generated on server side upon creation

	**id** is generated server side.

	

## Likes

**URL: ://api/author/{AUTHOR_ID}/post/{POST_ID}/**



*   **GET** list of likes for a POST (the POST was made by AUTHOR)
    *   Request: No body
    *   Response: 200 OK, list of Likes

**URL: ://api/author/{AUTHOR_ID}/post/{POST_ID}/comments/{COMMENT_ID}/likes/**



*   **GET** list of likes for COMMENT (the POST was made by AUTHOR)
    *   Request: No body
    *   Response: 200 OK, list of Likes

## Liked

**URL: ://api/author/{AUTHOR_ID}/liked/**



*   **GET** list of things that AUTHOR liked.
    *   Request: No body
    *   Response: 200 OK, list of Likes

## Inbox

**URL: ://api/author/{AUTHOR_ID}/inbox/**
* Requires basic authentication with credentials of a user from our database


*   **GET** list of Posts, Follow, Likes from inbox of AUTHOR
    *   Request: No body
    *   Response: 200 OK, list of Posts, Follow, Likes
*   **POST** send a Post/Follow/Like to the inbox of AUTHOR 
    *   Request: Post/Follow/Like
    *   Response: 200 OK, no body.
*   **DELETE** clear inbox of AUTHOR
    *   Request: No body
    *   Response: 204 No Content, no body.


## Custom endpoints
We have created custom endpoints for other groups and our frontends to use.

### Author for User
**URL: ://api/auth-user/{USERNAME}/**
*   **GET** Author associated to the user with USERNAME
	* Request: No body
	* Response: 200 OK, Author


### Author list
**URL: ://api/authors/**
*   **GET** all existing authors
	* Request: No body
	* Response: 200 OK, list of Authors


### Nodes
**URL: ://api/nodes/**
*   **GET** get all connected nodes (refer to [Connection](#connection))
	* Request: No body
	* Response: 200 OK, list of Nodes


### Public posts
**URL: ://api/public-posts/**
*   **GET** get all post marked as public
	* Request: No body
	* Response: 200 OK, list of Posts


### Friends list
**URL: ://api/author/{AUTHOR_ID}/friends/**
*   **GET** get friends of AUTHOR
	* Request: No body
	* Response: 200 OK, list of Authors


### Following List
**URL: ://api/author/{AUTHOR_ID}/following/**

*   **GET** a list of authors that AUTHOR is following
    *   Request: No body
    *   Response: 200 OK, List of Authors


### Following
**URL: ://api/author/{AUTHOR_ID}/following/{FOREIGN_AUTHOR_ID}/**
* Requires basic authentication with credentials of a user from our database

*   **GET** check if AUTHOR is following FOREIGN_AUTHOR
    *   Request: No body
    *   Response: 200 OK, Follow
*   **PUT** add Author as following FOREIGN_AUTHOR
    *   Request: the author
    *   Response: 201 Created.
*   **DELETE** AUTHOR from following FOREIGN_AUTHOR
    *   Request: No body
    *   Response: 204 No Content, no body.

## Models
Common objects returned in responses are listed here. To clarify what a field is used for, refer to the [original project requirements.](https://github.com/CMPUT404W21T02/CMPUT404-project-socialdistribution/blob/master/project.org) 

### Author
```javascript
{
    "type":"author",      
    "id":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
    "host":"http://127.0.0.1:5454/",
    "displayName":"Lara Croft", 
    "url":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
    "github": "http://github.com/laracroft"
}
```

### Follow
```javascript
{
    "type": "follow",      
    "actor":{
        "type":"author",
        "id":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
        "url":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
        "host":"http://127.0.0.1:5454/",
        "displayName":"Greg Johnson",
        "github": "http://github.com/gjohnson"
    },
    "object":{
        "type":"author",
        "id":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
        "host":"http://127.0.0.1:5454/",
        "displayName":"Lara Croft",
        "url":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
        "github": "http://github.com/laracroft"
    }
}
```

### Post
```javascript
{
    "type":"post",
    "title":"A post title about a post about web dev",
    "id":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/764efa883dda1e11db47671c4a3bbd9e",
    "source":"http://lastplaceigotthisfrom.com/posts/yyyyy",
    "origin":"http://whereitcamefrom.com/posts/zzzzz",
    "description":"This post discusses stuff -- brief",
    "contentType":"text/plain",
    "content":"testContent",
    "author":{
        "type":"author",
    	"id":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
    	"host":"http://127.0.0.1:5454/",
    	"displayName":"Lara Croft",
    	"url":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
    	"github": "http://github.com/laracroft"
    },
    "categories":["web","tutorial"],
    "count": 1023,
    "size": 50, 
    "comments":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/de305d54-75b4-431b-adb2-eb6b9e546013/comments",
    "published":"2015-03-09T13:07:04+00:00",
    "visibility":"PUBLIC",
    "unlisted":false
}
```

### Like
```javascript
{        
     "type": "Like",
     "author":{
         "type":"author",
         "id":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
         "host":"http://127.0.0.1:5454/",
         "displayName":"Lara Croft",
         "url":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
         "github":"http://github.com/laracroft"
     },
     "object":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/764efa883dda1e11db47671c4a3bbd9e"
}
```

### Comment
```javascript
{
    "type":"comment",
    "author":{
        "type":"author",
        "id":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
        "url":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
        "host":"http://127.0.0.1:5454/",
        "displayName":"Greg Johnson",
        "github": "http://github.com/gjohnson"
    },
    "comment":"Sick Olde English",
    "published":"2015-03-09T13:07:04+00:00",
    "id":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/de305d54-75b4-431b-adb2-eb6b9e546013/comments/f6255bb01c648fe967714d52a89e8e9c",
}
```