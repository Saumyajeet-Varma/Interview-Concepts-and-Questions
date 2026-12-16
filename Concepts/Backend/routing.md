# **Routing**

Routing means deciding where a request should go.  
It maps a URL \+ HTTP method to a specific handler/function.  
Routing is the process of mapping incoming HTTP requests to the correct handler based on URL and method.

Example:  
`GET /users`  
Routing decides get the data from `/users` path

# **Types of Routing**

### Static Routing

Fixed path  
Examples:

* `/users`
* `/about`
* `/contact`
* `/login`
* `/logout`

### Dynamic Routing

Uses variables  
Example:

* `/user/{id}`
    * Here id is the variable, it can be 1, 2, 10, anything.
    * These variables are called path params (parameters).

### Query Routing

It uses query parameters.  
Example:

* `/users?role=admin\&active=true`
    * Here `role=admin` and `active=true` are query params (parameters).
    * Written after `?` and separated by `&`

# **Why Routing is needed ?**

Without routing:

* Server won't know what to run
* All requests hit same code
* No structure

Routing gives:

* Clean API
* Organised backend
* RESTful endpoints
* Scalable architecture

# **Catch-All Route**

Catch-all route is a route that matches everything that wasn’t matched before.

For Example:  
We have `/users`, `/products`, and `/about`  
Client requests `/xyz`  
No route exists, hence the catch-all route handles it.

Example URL:  
`GET \*` or `/\*`

# **Route Versioning**

Route versioning means adding version number to your API routes so you can change APIs without breaking old clients.  
Examples:

* `/v1/users`
* `/v1/user/{id}`
* `/v1/user/{id}/posts`

The above example is of URL versioning (Most common)

You can also do Header versioning  
```
GET /users  
API-Version: 1
```

And Query versioning  
`/users?version=1`

### Route Deprecation

Deprecation means this route still works but will be removed soon.  
You warn developers to stop using the old version and use the new version.
