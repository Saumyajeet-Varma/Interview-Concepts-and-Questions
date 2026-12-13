# **What is a Backend ?**

A backend is the part of a software application that runs on the server and handles the logic, data, and communication behind the scenes. Users usually don’t see it directly, but it powers everything that happens when they interact with an app

Backend \= Server \+ Application logic \+ Database

It is responsible for:

* Processing requests
* Applying business logic
* Managing data
* Sending responses to the frontend

# **What happens when we open a website ?**

When a user opens a website by typing a URL in the browser, several processes occur behind the scenes to retrieve and display the webpage. These processes involve multiple systems working together, including the browser, DNS servers, web servers, backend applications, and databases.

Although this entire process usually takes only a few milliseconds, it involves several important steps.

**Step 01: Entering the URL**  
The process begins when the user enters a website address (URL) in a browser.

`https://www.example.com`

The browser recognizes that the user wants to access a resource from the internet and starts the process of locating the server that hosts the website

**Step 02: DNS lookup**  
Computers communicate using IP addresses, not domain names. Therefore, the browser must first find the IP address associated with the domain name

`example.com → 142.250.183.14`

The browser sends a request to the Domain Name System (DNS) to obtain the IP address of the website.

**Step 03: Establishing a connection**  
Once the IP address is obtained, the browser establishes a connection with the server using the TCP protocol.

If the website uses HTTPS, an additional TLS/SSL handshake occurs to establish a secure connection between the browser and the server.

This step ensures that the communication between the client and server is secure.

**Step 04: Sending an HTTP request**  
After the connection is established, the browser sends an HTTP request to the server.

```
GET / HTTP/1.1  
Host: example.com
```

This request asks the server to send the homepage of the website.

**Step 05: Server processes the request**  
The request reaches the web server, which may be running software such as:

* Nginx
* Apache
* Node.js
* FastAPI
* Django

The server determines how the request should be handled.

**Step 06: Database Interaction**  
Many websites store information in a database.  
The backend server may query the database using commands, and the database returns the requested data to the backend server.

**Step 07: Server sends response**  
After processing the request, the server sends an HTTP response back to the browser.

```
HTTP/1.1 200 OK  
Content-Type: text/html
```

**Step 08: Browser renders the page**  
The browser receives the response and begins rendering the webpage.  
It performs several tasks:

* Parses the HTML structure
* Loads CSS files for styling
* Executes JavaScript for interactivity
* Downloads images, fonts, and other assets.

The browser constructs a Document Object Model (DOM) and uses it to display the webpage visually

**Complete Process Summary**

1. The user enters a URL in the browser.
2. The browser performs a DNS lookup to find the server's IP address.
3. A connection is established between the browser and the server.
4. The browser sends an HTTP request.
5. The server processes the request.
6. The backend may interact with a database.
7. The server sends an HTTP response.
8. The browser renders the webpage for the user.

# **Why do we need a backend ?**

* Security
    * Frontend code runs in the user's browser, which means users can see the code and modify it.
* Database protection
    * Databases store critical information
    * If the frontend directly accesses the database, users could manipulate queries.
* Business logic
    * Application contain complex rules
    * These rules must be enforced on the server, otherwise users could bypass them by modifying frontend code.
* API Integration and Secret Keys
    * Many services require private API keys.
    * If these keys were stored in frontend code, anyone could steal them.
    * Backend servers store and use these keys securely.
