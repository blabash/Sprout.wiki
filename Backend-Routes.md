## HTML
* GET: /staticPagesController#root
## API Endpoints
### **Users**
* GET: /api/users         //user info
* POST: /api/user         //sign-up
### **Session**
* POST: /api/session      //login
* DELETE: /api/session    //logout
### **Posts**
* GET: /api/posts         //index of posts
* GET: /api/posts/:id     //post show
* POST: /api/posts        //create post
* PATCH: /api/posts/:id   //update post
* DELETE: /api/posts/:id  //delete post
### **Follows**
* POST: /api/users/:user_id/follows  //follow user
* DELETE: /api/users/:user_id/follows  //unfollow post
### **Likes**
* POST: /api/users/:post_id/likes  //like post
* DELETE: /api/users/:post_id/likes  //unlike post


