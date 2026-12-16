# **Backend Layers**

In a clean backend architecture, you often see **handler**, **service** and **repository** layers.  
They separate HTTP logic, business logic and database logic \- making code scalable, testable and clean.

# **Handler Layer (Controller)**

Handles HTTP request and response  
This is the layer that:

* Reads request body
* Reads params
* Reads headers
* Returns response

We need it so that HTTP logic doesn’t mix with business logic.  
Handler responsibilities:

* Parse request
* Call service
* Send response
* Status code

# **Service Layer (Business)**

This is brain of your application  
It contains:

* Validations
* Rules
* Workflows
* Logic
* Orchestration

We need it so that business logic should:

* Be reusable
* Be testable
* Not depend on HTTP
* Not depend on DB

Service responsibilities:

* Business rules
* Combining multiple repos
* Workflows
* Transformation

# **Repository Layer (Data Access)**

This layer talks to database  
It hides:

* Mongo queries
* SQL queries
* ORM logic

We need it so that database can change without affecting service  
Repository responsibilities:

* DB queries
* ORM
* Data fetching

# **Middlewares**

Middleware is a function that runs between request and response in the backend. It can modify request, block request, or continue request.  
Middle ware sits in the middle. (that’s why called middleware)

Middleware is used for common logic that many routes need  
Common use cases:

* Authentication
* Authorization
* Logging
* Validation
* Rate limiting
* Error handling
* Parsing tokens
* CORS
* Request transformation

# **`next` in Middleware**

`next` in middleware means “go to the next middleware / handler”  
It is a function you must call to continue request flow  
If you don’t call next, the request hangs.  
If you pass `error` as argument in `next`, it will jump to error middleware.

It is required because:

* Middleware does not send response
* Middleware just modifies request
* Middleware validates then continue

Don't call next if you already sent response (Failed responses)

# **Types of Middlewares**

| Middleware | Used for |
| :---- | :---- |
| Global Middleware | Runs for all routes |
| Route Middleware | Runs for specific route |
| Router Middleware | Runs for route group |
| Error Middleware | Handles errors |
| Security Middleware | Protects the app from attacks |
| Logging Middleware | Logs every request |
| Compression Middleware | Compresses response before sending to client |
| Data Parsing Middleware | Parses request body into usable format |

### Security Middleware

* CORS
* Rate limit
* Helmet

### Logging Middleware

* Morgan
* Winston

# **Request Context**

A shared object attached to a request that flows through middleware, handler, service.  
It stores data about current request.  
Simple Idea: Each request carries a context bag, and Context travels with the request.

We need it to share data across layers without passing arguments everywhere.

### Why not use Global variables ?

Because multiple requests run at the same time.  
Global variables might get overwritten.  
Request context is per request.
