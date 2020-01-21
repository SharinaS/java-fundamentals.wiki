## RESTful Routing
If I'm looking for info about a blog post, I include information about that in the path. It also refers to the way we write routes. When we have a site doing "restful" things, whenever we have a route related to a blog, we start the route with /blogpost, for example. 

## HTTP method, Path and C/R/U/D
get all blog posts
* HTTP method  - GET
* Path - /blogposts
* CRUD - R

get one blog post
* HTTP method - GET
* Path - /blogposts/{id}
* CRUD - R

add a new blog post
* HTTP method - POST
* Path - /blogposts
* CRUD - C

update a blog post
* HTTP method - PUT
* Path - /blogposts/{id}
* CRUD - U

delete a blog post
* HTTP method - DELETE
* Path - /blogposts/{id}
* CRUD - D

display a form to add a blog post
* HTTP method - GET
* Path - /blogposts/new
* CRUD - name static

form to edit
* HTTP method - GET
* Path - /blogposts/{id}/edit
* CRUD - R