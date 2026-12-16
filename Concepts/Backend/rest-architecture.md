# **API**

An API (Application Programming Interface) is basically a bridge that allows two software systems to communicate with each other.

Simple Analogy (Restaurant):

* You (client) wants food
* Kitchen (server) prepares food
* Waiter takes your order (request) and brings back the food (response)

The waiter is the API.

What API defines in tech terms:

* What requests you can make (endpoints)
* How to make them (methods like `GET`, `POST`)
* What you’ll get back (response format like JSON)

# **Types of APIs**

### REST (Representational State Transfer)

Everything is a resource, accessed via URLs  
**Key Characteristics:**

* Stateless (server doesn’t remember the client)
* Uses HTTP methods (`GET`, `POST`, `PUT`, `DELETE`)
* Typically JSON

**Examples**:

* `/users/10`
* `/products/21`

**When to use:**

* Standard web apps
* CRUD systems (which is 80% of apps)

This is the default choice as a developer.

### SOAP (Simple Object Access Protocol)

Strict protocol using XML messages  
**Key Characteristics:**

* Heavy and structures
* Uses WSDL (contract definition)
* Built-in security standards

**Example:**

```
<Envelope>
    <Body>  
        <GetUser></GetUser>  
    </Body>  
</Envelope>
```

**When to use:**

* Banking systems
* Enterprise legacy systems

Honestly, you’ll rarely choose this yourself.

### GraphQL

Client asks for exact data it needs  
**Key characteristics:**

* Single endpoint (`/graphql`)
* Flexible queries
* Avoids over-fetching / under-fetching

**Example:**

```
query {
    user(id: 1) {  
        name  
        email  
    }  
}
```

**When to use:**

* Complex frontend (React apps, dashboards)
* Multiple related data sources

Great for your kind of projects (React \+ APIs).

### gRPC

High-performance communication using **Protocol Buffers**  
**Key characteristics:**

* Binary (faster than JSON)
* Strongly types
* Supports streaming

**Example:**

```
service UserService {
    rpc GetUser (UserRequest) returns (UserResponse);  
}
```

**When to use:**

* Microservices communication
* High-performance systems

Used heavily in companies like Google.

### Websockets (Event-driven / Real-time)

Persistent connection for real-time data  
**Key characteristics:**

* Bi-directional communication’
* No repeated HTTP requests
* Low latency

**When to use:**

* Chat Apps
* Live dashboards

### Comparison Snapshot of all APIs

| Architecture | Style | Best for |
| :---- | :---- | :---- |
| REST | Request-response | General apps |
| SOAP | Protocol-heavy | Enterprise |
| GraphQL | Query-based | Complex UI |
| gRPC | High-performance | Microservices |
| WebSockets | Real-time | Live apps |

# **Why the name REST ?**

The name REST (Representational State Transfer) sounds fancy, but it is actually very literal once you break it down

### Representational

You never get the actual resource from the server.  
You get a representation of it.  
The JSON client receives is actually a representation of the real data.

### State

This is about the state of the resource, not the server session.  
Example:

* `/users/10` \- user exists with the name “Samm”
* After update \- name becomes “Saumyajeet”

The state of the resource has changed.

### Transfer

Client and server transfer representations back and forth

# **The 6 REST Constraints**

### Client-Server Separation

Frontend and backend are independent systems; Client handles UI and backend handles data and logic.  
You can swap frontend without changing backend.

### Statelessness

Every request must contain all the information needed  
Server doesn’t remember previous requests  
Easy scaling and No session headaches.

### Cacheable

Responses should say whether they can be cached  
Reduces server load and Improves performance.

### Uniform Interface

This is where most devs mess up  
It has 4 sub-parts:

* **Resource Identification**
    * Use URLs to represent resources not http.
        * **`/users/10` ✅**
        * **`/orders/21` ✅**
        * **`/getUser?id=10` ❌**
* **Manipulation via Representations**
    * Client modifies resources using data (JSON)
* **Self-descriptive Messages**
    * Each request tells server everything
        * Headers
        * Method
        * Body
    * No guessing required
* **HATEOAS** (rarely implemented)
    * Hypermedia links guide client
    * Example:
    ```      
    {
          "user": "Samm",  
          "orders": "/users/1/orders"  
    }
    ```

### Layered System

Client doesn’t know if it is talking to:

* Actual server
* Proxy
* Load balancer
* Cache layer

Why it matters:

* Security
* Scalability

### Code on Demand (Optional)

Server can send executable code (like JS)  
Rarely used in APIs, more relevant to web

# **Naming Conventions**

* Use nouns, not verbs
* Use plural resource names
* Use hierarchical structure for relationships
* Use HTTP methods properly
* Use query params for filtering, not paths
* Use hyphens, not underscore or CamelCase
* Avoid deep nesting (keep it clean)
* Use consistent naming
* Use meaningful resource names
* Version your API
