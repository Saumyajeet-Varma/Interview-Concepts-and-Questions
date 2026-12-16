# **Authentication**

Authentication is the process where the backend verifies user identity  
“Who are you ?”

# **Types of Authentication**

### Stateful Authentication

Server stores user state (session).  
Server must remember:

* User id
* Login time
* Session expiry

Features and problems:

* Easy logout
* Not scalable
* Requires storage

**Session Authentication (Stateful)**  
Flow:

* Login
* Create session
* Store in DB
* Send cookie

Server:

* Finds session
* Gets user
* Allows access

Sessions are stored in:

* Memory
* Redis
* Database

### Stateless Authentication

Server does not store anything.  
Client send a token every request.  
Server only verifies token, not store.  
Features and problems:

* Scalable
* Microservice friendly
* Logout harder

**JWT Authentication (Stateless)**  
JWT is JSON Web Token  
Server returns a token.

Flow:

* Login
* Server generate JWT
* Client stores
* Send header
* Server verify token

Server:

* Verifies signature
* Extracts user
* No DB lookup

### API Key Authentication

Used for:

* Server-to-server
* Public APIs

Client sends:

* API key through header
* `X-api-key: xyz123`

Server:

* Checks key
* Allow access

### OAuth (Delegation Authorization)

OAuth lets you login using another provider  
Flow:

* Google login
* Google returns token
* Backend trusts google

OAuth is authorization, not authentication.  
It says user allowed Google to share info

OAuth roles:

* Resource owner \- user
* Client \- your app
* Authorization server \- Google
* Resource server \- API

### OIDC (OpenID Connect)

OIDC is authentication on OAuth

* OAuth \- “what you can access”
* OIDC \- “Who are you”

# **JWT**

JWT is a token format used for authentication and authorization.  
It is stateless: server does not store sessions.  
Want to learn more ? [jwt.io](http://jwt.io)

### JWT Structure

Example of JWT: eyJhbGciOiJIUzI1NiIsInR5cCI6...  
JWT has 3 parts:

* Header
    * Contains algorithm info
    * `{ “alg”: “HS256”, “typ”: “JWT” }`
* Payload
    * Contains user data (claims)
    * `{ “user\_id”: 10, “email”: “samm@test.com”, “exp”: “3600” }`
* Signature
    * Server signs token
    * This prevents tampering
    * `HMACSHA256(base64(header) \+ “.” \+ base64(payload), secret)`

### JWT Authentication Flow

* Login
    * Backend verifies user
    * Created JWT
    * Returns token
* Client stores token in
    * localStorage
    * Cookie
    * Memory
* Client sends token
* Backend verifies token
    * Verifies signature
    * Checks expiry
    * Extracts user (payload)
    * Allows request

### Advantages of JWT

* Stateless
* Scalable
* Fast
* Microservices friendly
* No DB lookup

### Disadvantages of JWT

* Logout hard
* Revoke hard
* Token size large
* Must handle expiry

### Access token and Refresh token (JWT)

* Access token:
    * Short lived
    * Used for API calls
* Refresh token:
    * Long lived
    * Used to get new access token

# **OAuth (Open Authorization)**

OAuth is authorization framework, not token.  
It allows login using Google / GitHub / Facebook.  
User does not give password to the app.  
Want to learn more ?

### Delegation

A user allows one application to act on their behalf to access another service without sharing their password.

### OAuth Roles

| Role | Example |
| :---- | :---- |
| Resource Owner | User |
| Client | Your App |
| Authorization Server | Google |
| Resource Server | Google API |

### OAuth Flow

* User clicks login with Google
* Redirect to Google
* User logs in to Google
* Google returns authorization code
* Backend exchange code
* Backend call Google API

# **JWT vs OAuth**

| Feature | JWT | OAuth |
| :---- | :---- | :---- |
| Type | Token format | Authorization framework |
| Purpose | Authentication | Delegated authorization |
| Used for | Login | Login with Google |
| Server issues | Yes | Provider issues |
| Stateless | Yes | Yes |
| Contains user info | Yes | Not always |

### When to use JWT

* Building your own login
* API authentication
* Microservices
* Mobile apps

### When to use OAuth

* Login with Google / GitHub
* Third-party access
* SSO

# **Evolution of Authentication**

### Basic Password Authentication (Early Web)

How it worked:

* User enters username \+ password
* Backend checks DB
* If correct then login

Problems:

* Password sent every request (sometimes)
* No session control
* Hard to scale
* Insecure

### Session-Based Authentication (Cookie Auth)

Web introduced session \+ cookies  
Flow:

* Login with password
* Server creates session
* Server stores session in memory/DB
* Client gets cookie
* Cookie sent every request

Now this is more secure but there are problems like:

* Server must store sessions
* Hard to scale (multiple servers)

### Token-Based Authentication (API Era)

With REST APIs and mobile apps, token introduced  
Instead of session:

* Server sends token
* Client stores token
* Client sends token each request

Features:

* Stateless
* Scalable
* Mobile friendly

### JWT Authentication (Modern Standard)

JWT is JSON Web Token  
Server signs token and payload may contains: user\_id, role, expiry  
Features:

* No DB lookup required
* Fast
* Stateless

Problem:

* Can’t revoke easily

### Refresh Token Authentication

To solve the problem of JWT, Refresh tokens are introduced  
Solution:

* Short lived access token
* Long lived refresh token

Features:

* Secure
* Modern standard

### OAuth Authentication (Social Login)

Login using:

* Google
* GitHub
* Facebook

User doesn’t give password to your app  
Flow:

* Google login
* Google verifies
* Google sends token
* Backend trusts

Feature:

* Secure
* No password storage

### OpenID Connect (Identity Layer)

Built on OAuth  
Used for:

* Login with Google
* Login with Microsoft

OAuth \- Authorization  
OIDC \- Authentication

### Multi-Factor Authentication (MFA)

Add second step:

* OTP
* SMS
* Email
* Authenticator app
* Biometric

Much more secure

### Passwordless Authentication (Modern Trend)

No password at all:

* Magic link email
* OTP login
* Biometric
* Passkeys

### Passkeys / WebAuthn (Latest)

Uses:

* Fingerprint
* Face ID
* Device auth

No password stored.

# **Authorization**

Authorization is the process of deciding what a user is allowed to do after they are authenticated  
“What can you access ?”

# **Authorization Models**

### Role-Based Access Control (RBAC)

Access based on roles  
Examples:

* Admin
* User

### Permission-Based Authorization

Access based on permission  
Example:

* Read
* Write
* Delete

### Attribute-Based Access Control (ABAC)

Access based on attributes  
Example:

* User department
* Time
* Location

### Resource-Based Authorization

Access based on resource ownership  
Example:

* User can edit their own post
