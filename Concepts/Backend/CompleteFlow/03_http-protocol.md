# **HTTP**

HTTP is the protocol used for communication between browser (client) and server on the web.  
When you open a website:

* Your browser sends an HTTP request
* Server processes it
* Server sends back an HTTP response
* Browser renders the page

Two core ideas about HTTP:

* Client-Server Model
* Stateless

### Client-Server Model

This is how the web is structured.  
Client requests data and server responds with data.

### Stateless

HTTP is stateless.  
It means that the server does not remember previous requests.  
Each request is independent.

Why is stateless good ?

* Scalable
* Easier load balancing
* No memory overhead
* Simple architecture

# **TCP**

TCP (Transmission Control Protocol) is a reliable, connection-oriented protocol used to send data between client and server.  
It ensures:

* Data reaches destination
* Data is in correct order
* No data loss
* No duplicates

TCP is used by:

* HTTP
* HTTPS
* FTP
* SMTP
* Almost all web communication.

### TCP is connection-oriented

Before sending data. TCP creates a connection between client and server.  
This is called a TCP handshake.

**Step 01: Client says “Can we talk ?”**  
`SYN`

**Step 02: Server says “Yes”**  
`SYN-ACK`

**Step 03: Client says “Ok let’s start”**  
`ACK`

Connection Established  
After a connection is established, HTTP runs on top of TCP.

# **The OSI Model**

The OSI Model explains how data moves from one computer to another in 7 layers.  
Each layer has a specific job.

| 7 | Application | Closer to the user, this is where the browser talks to the server. |
| :---- | :---- | :---- |
| 6 | Presentation | Handles encryption, compression, and formatting. |
| 5 | Session | Manages connection sessions. This layer is responsible for open, maintain and close session. |
| 4 | Transport | This is where TCP and UDP live. This layer is responsible for reliable transfer and packet ordering. |
| 3 | Network | Handles IP addressing, this layer decides where data should go. |
| 2 | Data Link | Handles MAC address, local network transfer and frames. |
| 1 | Physical | Actual hardware. |

Easy trick to remember: All People Seem To Need Data Processing.

### Full Data Flow

Sender side:   
`Application → Presentation → Session → Transport → Network → Data Link → Physical`

Receiver side:  
`Physical → Data Link → Network → Transport → Session → Presentation → Application`

# **HTTP Versions Overview**

| Version | Year | Connection | Speed | Key feature |
| :---- | :---- | :---- | :---- | :---- |
| HTTP/1.0 | 1996 | New connection per request | Slow | Simple |
| HTTP/1.1 | 1997 | Keep-alive | Faster | Persistent connection |
| HTTP/2 | 2015 | Single connection | Very fast | Multiplexing |
| HTTP/3 | 2022 | QUIC (UDP) | Fastest | No TCP |

# **HTTP Request and Response**

### HTTP Request

Sent by client (browser, frontend, curl, Postman)  
It has 3 main parts:

* **Request line**: It contains Method, Path and Version.
* **Headers**: Metadata about request.
* **Body (Optional)**: data sent in POST, PUT and PATCH call

```
POST /login HTTP/1.1  
Host: example.com  
Content-Type: application/json  
Authorization: Bearer token123

{  
"email": "user@gmail.com",  
"password": "123456"  
}
```

### HTTP Response

Sent by server  
It also has 3 main parts

* **Status line**: It contains Version, Status code, Message
* **Headers**: Metadata about response
* **Body**: Actual data

```
HTTP/1.1 200 OK  
Content-Type: application/json  
Content-Length: 52

{  
"message": "Login successful",  
"token": "abc123"  
}
```

# **HTTP Headers**

HTTP headers are grouped by who sends the and what they do.  
Below mentioned are the main types.

| Header | Description | Example                                                                                             |
| :---- | :---- |:----------------------------------------------------------------------------------------------------|
| Request Headers | Tell server what client wants | `Authorization`, `User-Agent`, `Accept`, `Host`, `Cookie`, `Content-Type`                           |
| Response Headers | Tell client about response | `Content-Type`, `Set-Cookie`, `Server`, `Location`, `Content-Length`                                |
| General Headers | Used in both request and response | `Cache-Control`, `Connection`, `Date`, `Via`                                                        |
| Representation Headers | Describe body data | `Content-Type`, `Content-Length`, `Content-Encoding`, `Content-Language`                            |
| Security Headers | Protect app from attacks | `Strict-Transport-Security`, `Content-Security-Policy`, `X-Frame-Options`, `X-Content-Type-Options` |
| Authentication Headers | Used in JWT auth, Basic auth, OAuth | `Authorization`, `WWW-Authenticate`                                                                 |
| Caching Headers | Control browser caching | `Cache-Control`, `ETag`, `Expires`, `If-Modified-Since`                                               |

# **HTTP Methods**

HTTP Methods define what action the client wants to perform on the server.

| Method | Purpose | Body | Example |
| :---- | :---- | :---- | :---- |
| `GET` | Fetch data | No | Get users |
| `POST` | Create data | Yes | Create user |
| `PUT` | Update (full) | Yes | Replace user |
| `PATCH` | Update (partial) | Yes | Update email |
| `DELETE` | Remove data | No | Delete user |

### `HEAD` Method

`HEAD` is same as GET, but returns headers only (no body).  
We use `HEAD` to check:

* If resource exists
* Content type
* Content size
* Last modified time

### `OPTIONS` Method

`OPTIONS` asks what methods are allowed on this endpoint.  
We use `OPTIONS` for:

* CORS preflight
* API capability check
* Check allowed methods

**Preflight Request:**  
A preflight request is a browser-sent `OPTIONS` request sent before the actual request to check if the server allows it (CORS).  
It’s like asking permission before sending the real request.

### Idempotent vs Non-Idempotent Methods

Idempotent \= same result multiple times.  
Idempotent:

* `GET`
* `PUT`
* `DELETE`

Non-Idempotent

* `POST`

# **HTTP Status Codes**

HTTP status codes are returned by the server to tell what happened to the request.  
These are 3-digit numbers.

| Range | Meaning |
| :---- | :---- |
| 1xx | Information |
| 2xx | Success |
| 3xx | Redirection |
| 4xx | Client error |
| 5xx | Server error |

### 1xx \- Informational

* 100: Continue
* 101: Switching protocols

### 2xx \- Success

* 200: OK
* 201: Created
* 204: No content

### 3xx \- Redirection

* 301: Moved permanently
* 302: Found
* 304: Not modified

### 4xx \- Client error

* 400: Bad request
* 401: Unauthorized
* 403: Forbidden
* 404: Not found
* 405: Method not allowed

### 5xx \- Server error

* 500: Internal server error
* 502: Bad gateway
* 503: Service unavailable

# **HTTP Caching**

HTTP caching lets the browser store responses and reuse them instead of calling the server again.  
Result:

* Faster loading
* Less server load
* Less network usage

### Strong Caching

Server sends:

* `Cache-Control: max-age=3600`
    * Meaning \- Cache for 3600 seconds (1 hour)
* `Cache-Control: no-cache`
    * Browser must revalidate
* `Cache-Control: no-store`
    * Never cache (login, tokens)
* `Cache-Control: public`
    * Cache anywhere (CDN allowed)
* `Cache-Control: private`
    * Cache only in browser

### Revalidation Caching

Browser asks the server “Is my cached data still valid ?” before using it.  
If unchanged, server returns 304 Not Modified.  
If changes, server returns 200 OK with new data.  
Uses:

* `ETag`
* `Last-Modified`

# **Content Negotiation**

Content Negotiation means client tells the server what format it wants, server responds in that format.   
E.g.: JSON, XML, HTML, Image, Language.

Request headers used in Content negotiation:

* `Accept: application/json`
* `Accept-Language: en-US, hi-IN`
* `Accept-Encoding: gzip, br`
* `Accept-Charset: utf-8`

Response headers used in Content negotiation:

* `Content-Type: application/json`
* `Content-Language: en-US`
* `Content-Encoding: gzip`
* `Content-Type: application/json; charset=utf-8`

# **HTTP Compression**

Compression reduces response size so data travels faster over the network.  
Server compresses and client decompresses.  
Result:

* Faster APIs
* Less bandwidth
* Smaller responses

Request header contains `Accept-Encoding: gzip`, `br` and Response header contains `Content-Encoding: gzip`, It means client support gzip and brotli, and response sends compressed data using gzip.  
gzip and brotli are compression algorithms.

# **Persistent Connections**

A persistent connection means one TCP connection is reused for multiple HTTP requests, instead of creating a new connection every time.

In HTTP/1.0, Each request opens a new TCP connection:

* Slow
* Many TCP handshakes
* Overhead

But with persistent connection HTTP/1.1, one connection is reused, hence much faster.

### `keep-alive`

`keep-alive` is the header used to enable persistent connection.  
`Connection: keep-alive`  
Meaning: Don’t close the connection after response.

### Closing connection

`Connection: close`  
Server closes TCP connection.

# **Handling large request and response**

When requests/responses are large (files, videos, big JSON), HTTP uses **Multipart requests** and **Streaming responses** to avoid loading everything into memory.

### Multipart Request

Used when a client sends large data in parts.  
Common for:

* File upload
* Image upload
* Form \+ file
* Multiple files

Header: `Content-Type: multipart/form-data`

Without multipart: whole file loaded in memory.  
With multipart: chunks are loaded in memory.

### Streaming Response

Server sends response in chunks, not all at once.  
Used for:

* Video streaming
* Large CSV files
* AI streaming response
* Large file download

Without streaming: Server loads everything first, high memory usage.  
With streaming: Server sends gradually, Client receives while generating.

# **SSL and TLS**

SSL \- Secure Socket Layer  
TLS \- Transport Layer Security

We use SSL/TLS to make communication over the internet secure.   
Without them, HTTP is completely readable and modifiable.

They provide 3 core security guarantees:

* Encryption
    * Prevents attackers from reading data.
* Authentication
    * Ensures you’re talking to the real server, not a fake one.
    * Prevents MITM (man-in-the-middle) attacks.
* Integrity
    * Prevents data modification during transit.

SSL is the original protocol, now deprecated  
TLS is an improved, secure successor, used today.

# **HTTPS**

HTTP \- HyperText Transfer Protocol Secure

HTTPS is HTTP with encryption using TLS.  
So instead of sending plain data, HTTPS sends encrypted data.

HTTPS gives 3 things:

* Encryption
* Authentication
* Integrity

How HTTPS works:

* **STEP 01**: TCP connection
* **STEP 02**: TLS handshake
* **STEP 03**: Encrypted HTTP communication
