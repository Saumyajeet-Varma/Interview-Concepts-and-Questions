# IP Address

An IP (Internet Protocol) address is a logical address assigned to a network interface. It helps identify a device or interface and allows network traffic to be routed to it.

Think of an IP address like a postal address.
- IP address identifies the network destination.
- Port identifies the application or service on that destination.

How to check IP a destination ?
```bash
nslookup <domain_name>

nslookup google.com
nslookup github.com
nslookup example.com
```

Example:
```
Google Server: 192.178.174.100
Your Laptop:   192.168.1.5
Backend VM:    10.0.2.5
Database VM:   10.0.3.10
```

> When you visit https://google.com, your browser needs to discover the IP address associated with the domain and then establish a connection to the server.

## Types of IP Address

### Public IP

- Routable over the public internet.
- Used for internet-facing servers and network gateways.
- Must still be allowed through firewall and other access controls.

Example: `192.178.174.100`

### Private IP

Used inside private networks such as home networks, corporate networks, and cloud VPCs.

**Private IPv4 ranges**:

| CIDR            | Address Range                     |
|-----------------|-----------------------------------|
| `10.0.0.0/8`     | 10.0.0.0 – 10.255.255.255          |
| `172.16.0.0/12`  | 172.16.0.0 – 172.31.255.255        |
| `192.168.0.0/16` | 192.168.0.0 – 192.168.255.255       |

> Private IP addresses are not directly routed across the public internet

**IPv4 vs IPv6**

| Feature              | IPv4          | IPv6            |
|----------------------|---------------|-----------------|
| Address Size         | 32 bits       | 128 bits         |
| Format               | Decimal       | Hexadecimal      |
| Example              | `192.168.1.10` | `2001:db8::1`    |
| Address Availability | Limited       | Extremely large |

## Statis vs Dynamic IP

### Static IP

An address that remains assigned to a resource until deliberately changed.

Useful for:
- Public endpoints that need a stable address
- Network allowlisting
- Infrastructure requiring predictable addressing

### Dynamic IP

An address assigned automatically, often through DHCP or cloud networking.

Useful for:
- Laptops
- Temporary VMs
- Autoscaling workloads

# DNS (Domain Name System)

DNS translates human-readable domain names into IP addresses.

Instead of remembering `192.178.174.100`, we use google.com

DNS allows applications to locate servers using names intead of hardcoding IP addresses

## DNS Resolution Flow

```
User enters https://google.com
             |
             v
         Browser
             |
             v
    DNS Cache Check
             |
             v
   Operating System Cache
             |
             v
       DNS Resolver
             |
             v
    Root DNS Server
             |
             v
     .com DNS Server
             |
             v
  google.com Authoritative DNS
             |
             v
      Returns IP Address
             |
             v
      Browser Connects
             |
             v
        Google Server
```

> This is a simplified flow. In reality, DNS caches at different layers may allow the resolver to skip some of these steps.

## DNS Components

| Component                | Responsibility                               |
|--------------------------|----------------------------------------------|
| DNS Resolver             | Finds the answer for the client              |
| Root DNS Server          | Directs resolver toward the appropriate TLD  |
| TLD DNS Server           | Directs resolver toward authoritative DNS    |
| Authoritative DNS Server | Holds the actual DNS records for a domain    |

## DNS Record Types

| Record | Purpose                  | Example                         |
|--------|--------------------------|---------------------------------|
| A      | Maps domain to IPv4      | `api.example.com → 10.0.1.10`   |
| AAAA   | Maps domain to IPv6      | `api.example.com → IPv6`        |
| CNAME  | Alias for another domain | `www.example.com → example.com` |
| MX     | Mail server routing      | Email delivery                  |
| TXT    | Stores text information  | Domain verification             |

## DNS TTL

TTL means Time To Live.

It determines how long a DNS response may be cached before it needs to be refreshed.

Example:
```
api.example.com
IP: 10.0.1.10
TTL: 300 seconds
```

## Why DNS is important

- Applications can use stable domain names.
- Server IPs can change without requiring application code changes.
- Supports load balancing and failover.
- Enables service discovery in cloud and Kubernetes environments.

# Ports

An IP address identifies the network destination, while a port identifies a communication endpoint associated with an application or service.

A port is a 16-bit number. Port Range: 0 - 65535

One machine can run multiple services because each service can listen on a different port.

Example:
```
192.168.1.10:80       → HTTP Server
192.168.1.10:443      → HTTPS Server
192.168.1.10:22       → SSH
192.168.1.10:3000     → Node.js Backend
192.168.1.10:5432     → PostgreSQL
192.168.1.10:6379     → Redis
```

## Common Ports

| Port | Protocol / Service                  |
|------|-------------------------------------|
| 22   | SSH                                 |
| 53   | DNS                                 |
| 80   | HTTP                                |
| 443  | HTTPS                               |
| 3000 | Common development application port |
| 3306 | MySQL                               |
| 5432 | PostgreSQL                          |
| 6379 | Redis                                |
| 8080 | Common alternate HTTP application port |

## How Ports work

Suppose a backend server is listening on port 8080.

```
Client
  |
  | Request to 10.0.2.5:8080
  v
Server
  |
  | Operating System identifies port 8080
  v
Backend Application
  |
  v
Response
```

The operating system maintains networking information and delivers incoming traffic to the appropriate socket.

### Socket

A socket is a communication endpoint used by an application.

A TCP connection is identified by a four-tuple:
- Source IP
- Source Port
- Destination IP
- Destination Port

Example:
```
Client:  192.168.1.5:51000
Server:  10.0.2.5:8080
```

The source port is usually dynamically selected by the client.

# TCP nad UDP

IP handles addressing and packet delivery between network destinations.

TCP and UDP provide transport-layer communication.

## TCP (Transmission Control Protocol)

TCP provides reliable, ordered delivery of data.

Characteristics:
- Connection-oriented
- Reliable delivery
- Retransmits lost data
- Maintains data ordering
- Flow control
- Congestion control

Common use cases:
- HTTP and HTTPS
- Database connections
- SSH
- Backend service communication

### TCP Connection Establishment

TCP uses a three-way handshake.

```
Client                     Server
  |                           |
  |------ SYN --------------> |
  |                           |
  |<----- SYN + ACK ----------|
  |                           |
  |------ ACK --------------> |
  |                           |
  |     Connection Ready      |
```

## UDP (User Datagram Protocol)

UDP is connectionless and does not provide built-in reliable delivery or ordering.

Characteristics:
- Low overhead
- No connection handshake
- No built-in retransmission
- No guaranteed delivery or ordering

Common use cases:
- DNS queries
- Real-time voice and video
- Online gaming
- Some streaming and telemetry systems

## TCP vs UDP

| Feature     | TCP                 | UDP                    |
|-------------|---------------------|------------------------|
| Connection  | Connection-oriented | Connectionless         |
| Reliability | Built-in            | Not guaranteed         |
| Ordering    | Maintained          | Not guaranteed         |
| Handshake   | Yes                 | No                     |
| Overhead    | Higher              | Lower                  |
| Typical Use | Web, database       | DNS, real-time traffic |

# Subnets and Network Segmentation

A subnet is a logical division of an IP network into a smaller address range.

Subnets help organize infrastructure and control network communication.

Example:
```
VPC: 10.0.0.0/16
      |
      |---- Frontend Subnet
      |       10.0.1.0/24
      |
      |---- Backend Subnet
      |       10.0.2.0/24
      |
      |---- Database Subnet
              10.0.3.0/24
```

Why ?
- Security
- Isolation
- Control network traffic
- Organize infrastructure
- Reduce blast radius
- Support different routing requirements

## CIDR Notation

CIDR stands for Classless Inter-Domain Routing

Example: </br>
`10.0.1.0/24`, `/24` means the first 24 bits represent the network prefix. </br>
IPv4 has 32 bits, so: `Host bits = 32 - 24 = 8` </br>
Total addresses: `2^8 = 256`

In a typical IPv4 `/24` subnet, 256 addresses exist, with 254 usable host addresses under conventional network and broadcast rules.

### CIDR Examples

| CIDR          | Total IPv4 Addresses |
|---------------|----------------------|
| `10.0.0.0/8`  | 16,777,216            |
| `10.0.0.0/16` | 65,536                |
| `10.0.0.0/24` | 256                   |
| `10.0.0.0/28` | 16                    |

> Some cloud providers reserve additional addresses within subnets, so usable capacity may differ.

## Network Segmentation Example:

```
Internet
   |
   v
Frontend Subnet
   |
   v
Backend Subnet
   |
   v
Database Subnet
```

# Routing and Route Tables

Routing determines where network packets should go next to reach their destination.

A router uses routing information to forward packets between networks.

Example:
```
Frontend: 10.0.1.10
Backend:  10.0.2.10
Database: 10.0.3.10
```

Traffic from the frontend to the backend must be routed between their respective subnets.

## Route Table

A route table contains rules that determine where traffic should go based on its destination.

Example:
| Destination   | Target               |
|---------------|----------------------|
| `10.0.0.0/16`  | Internal VPC network |
| `0.0.0.0/0`    | Internet Gateway     |

> 0.0.0.0/0 means all IPv4 destinations not covered by a more specific route.

## Routing Flow

```
Frontend Server
      |
      | Destination: 10.0.2.10
      v
  Route Table
      |
      | Matches internal VPC route
      v
  Backend Subnet
      |
      v
  Backend Server
```

> Routing decides where traffic goes. Firewall rules decide whether traffic is allowed.

# Firewalls and Security Groups

Firewalls control network traffic based on rules.

They can allow or deny traffic depending on:
- Source IP
- Destination IP
- Port
- Protocol
- Connection state
- Network interface or subnet

Example Architecture:
```
Internet
   |
   | Port 443
   v
Frontend
   |
   | Port 8080
   v
Backend
   |
   | Port 5432
   v
Database
```

## Firewall Rules

| Source   | Destination | Port | Action |
|----------|-------------|------|--------|
| Internet | Frontend    | 443  | Allow  |
| Frontend | Backend     | 8080 | Allow  |
| Backend  | Database    | 5432 | Allow  |
| Internet | Database    | 5432 | Deny   |
| Internet | Backend     | 8080 | Deny   |

## Security Groups

Security groups are cloud-level traffic filters attached to network interfaces or resources, depending on the cloud platform.

In AWS, security groups are stateful.

This means if an inbound connection is allowed, its return traffic is automatically permitted.

## Network ACLs

Network Access Control Lists (ACLs) operate at the subnet level in AWS.

They are stateless, meaning inbound and outbound traffic need separate rules.

## Security Group vs Network ACL

| Feature        | Security Group                                  | Network ACL                  |
|----------------|--------------------------------------------------|-------------------------------|
| Scope          | Resource / network interface                    | Subnet                        |
| Stateful       | Yes                                              | No                            |
| Rules          | Allow rules                                      | Allow and deny rules          |
| Return Traffic | Automatically allowed for permitted connection  | Must be permitted separately  |

# NAT (Network Address Translation)

NAT translates IP addresses as network traffic passes through a network device or gateway.

A common use case is allowing private servers to access the internet without assigning each one a public IP address.

Example:
```
Private Backend
IP: 10.0.2.5
      |
      v
NAT Gateway
Public IP: 54.23.11.8
      |
      v
Internet
```

Outbound Flow
```
Backend Server
10.0.2.5
      |
      | Request to external API
      v
NAT Gateway
      |
      | Source IP translated
      v
54.23.11.8
      |
      v
External API
```

> The external service sees the NAT gateway's public IP as the source of the request.

Return Flow:
```
External API
      |
      | Response to 54.23.11.8
      v
NAT Gateway
      |
      | Connection tracking / translation
      v
10.0.2.5
      |
      v
Backend Server
```

Why use NAT ?
- Private servers can access external services.
- Multiple private servers can share public IP addresses.
- Reduces the need to assign public IPs to every resource.
- Keeps private workloads from needing direct public internet addressing.

**Important:** NAT does not replace firewalls. NAT alone is not a complete security mechanism.

# Load Balancer

A load balancer distributes incoming traffic across multiple backend servers or application instances.

It helps improve availability, scalability, and traffic distribution.

Example:
```
             Internet
                |
                v
          Load Balancer
                |
        -----------------
        |       |       |
        v       v       v
      App 1   App 2   App 3
```

## Why Load Balacing ?

- Distribute traffic across instances
- Improve availability
- Avoid overloading one server
- Support horizontal scaling
- Detect unhealthy instances and stop routing traffic to them

## Health Checks

Load balancers periodically check whether backend instances are healthy. If a server fails its health check, traffic can be directed to other healthy instances.

Example: 
```
GET /health
```

## Types of Load Balancers

### Layer 4 Load Balancer

Operates primarily at the transport layer.

Can route traffic using:
- IP addresses
- TCP or UDP ports
- Transport-level connection information

### Layer 7 Load Balancer

Operates at the application layer.

Can route traffic using:
- HTTP hostname
- URL path
- HTTP headers
- Cookies

# VPC and Cloud Networking

VPC stands for Virtual Private Cloud.

It is a logically isolated virtual network in a cloud environment.

You define or configure the network address space, subnets, routing, and network access controls.

Example VPC:
```
VPC: 10.0.0.0/16
       |
       |---- Public Subnet
       |       10.0.1.0/24
       |       Load Balancer
       |
       |---- Private Backend Subnet
       |       10.0.2.0/24
       |       Application Servers
       |
       |---- Private Database Subnet
               10.0.3.0/24
               Database
```

## Important VPC Components

| Component        | Purpose                                                 |
|------------------|---------------------------------------------------------|
| VPC              | Isolated virtual network                                |
| Subnet           | Divides the VPC address space                           |
| Route Table      | Determines traffic paths                                 |
| Internet Gateway | Provides a path for public internet connectivity        |
| NAT Gateway      | Enables outbound internet access for private resources  |
| Security Group   | Controls traffic to resources                           |
| Network ACL      | Controls traffic at subnet boundaries                   |
| Load Balancer    | Distributes traffic across application instances        |

## Public vs Private Subnet

A subnet is generally considered public when its routing configuration provides a path to an internet gateway.

A private subnet generally does not provide a direct route to the internet gateway for its workloads.

A public IP alone does not guarantee internet access. Routing, firewall rules, and other network configuration must also permit it.

## Architecture
```
                       Internet
                          |
                          v
                   Internet Gateway
                          |
                          v
                  Public Subnet
                          |
                    Load Balancer
                          |
                          v
                 Private Subnet
                   Backend App
                          |
                          v
                 Private Subnet
                    Database
```

## Example in AWS

```
AWS VPC
   |
   |---- Public Subnet
   |       Load Balancer
   |
   |---- Private Subnet
   |       EC2 Backend
   |
   |---- Private Subnet
   |       RDS Database
```

## Example in GCP

```
Google Cloud VPC
   |
   |---- Subnet: Frontend
   |
   |---- Subnet: Backend
   |
   |---- Subnet: Database
```

> GCP VPCs are global resources, while their subnets are regional. This differs from the AWS VPC model, where subnets are associated with individual Availability Zones.

# Docker Networking

Docker networking allows containers to communicate with each other, the host machine, and external networks.

Each container can have its own network interface and IP address.

## Docker Bridge Network

The default bridge network on a typical Linux Docker host allows containers to communicate through a virtual network.

Example:
```
Docker Host
     |
     v
Docker Bridge Network
     |
     |---- Backend
     |       172.17.0.2
     |
     |---- Database
             172.17.0.3
```

## Docker Network Types

| Network | Description                                                                              |
|---------|------------------------------------------------------------------------------------------|
| Bridge  | Connects containers on the same Docker host                                              |
| Host    | Container uses host networking directly                                                  |
| None    | Container has no normal network connectivity                                             |
| Overlay | Connects containers across multiple Docker hosts in supported orchestration environments |

## Create a Custom Network

```bash
docker network create mynet
```

### Run backend

```bash
docker run -d \
  --name backend \
  --network mynet \
  backend-image
```

### Run database

```bash
docker run -d \
  --name db \
  --network mynet \
  postgres
```

> Containers attached to the same user-defined bridge network can generally resolve each other by container name.

## Port Mapping

Containers can listen on ports that are not directly accessible from outside the Docker network.

Example: `docker run -p 8080:3000 backend-image`

This means:
```
Host Port:      8080
Container Port: 3000
```

Flow:
```
Browser
   |
   | localhost:8080
   v
Docker Host
   |
   | Port Mapping
   v
Container Port 3000
   |
   v
Backend Application
```

# Kubernetes Networking

Kubernetes networking enables communication between Pods, Services, nodes, and external clients.

Kubernetes networking commonly uses:
- Pods
- Services
- DNS
- CNI
- Ingress
- Network Policies

## Kubernetes Networking Model

A common Kubernetes networking mode expects:
- Every Pod to have its own IP address.
- Pods to communicate across nodes without requiring application-level NAT between Pods.
- Services to provide stable access to a changing set of Pods.

> The exact implementation depends on the cluster networking provider and CNI

## Pods

A Pod is the smallest deployable unit in Kubernetes.

A Pod can contain one or more containers.

Containers in the same Pod share:
- Network namespace
- Pod IP address
- Port space
- Localhost networking

Example:
```
Pod
 |
 |---- Container A
 |
 |---- Container B
 |
 |
 Pod IP: 10.244.1.5
```

Containers in the same Pod can communicate using localhost.

Example:
```
Container A → localhost:8080 → Container B
```

> This works when the application in Container B listens on port 8080 on the shared Pod network namespace.

### Why Pods IPs Change

Pods are ephemeral.

They may be:
- Recreated after failure
- Replaced during deployment
- Scaled up or down
- Rescheduled onto another node

## Kubernetes Services

A Service provides a stable networking endpoint for a group of Pods.

Example:
```
backend-service
Cluster IP: 10.96.0.10
       |
       |---- Pod 1: 10.244.1.5
       |
       |---- Pod 2: 10.244.2.6
       |
       |---- Pod 3: 10.244.3.7
```

Traffic sent to the Service is directed to eligible backend Pods.

### Service Type

| Type         | Purpose                                                               |
|--------------|-----------------------------------------------------------------------|
| ClusterIP    | Internal access within the cluster                                    |
| NodePort     | Exposes a service through a port on cluster nodes                     |
| LoadBalancer | Requests an external or internal load balancer, depending on provider |
| ExternalName | Maps a Service name to an external DNS name                           |

### ClusterIP Example
```yml
apiVersion: v1
kind: Service
metadata:
  name: backend-service
spec:
  type: ClusterIP
  selector:
    app: backend
  ports:
    - port: 80
      targetPort: 8080
```

This means:
```
Service Port: 80
Pod Port:     8080
```

Service Flow:
```
Frontend Pod
     |
     | backend-service:80
     v
Backend Service
     |
     |---- Pod 1:8080
     |
     |---- Pod 2:8080
     |
     |---- Pod 3:8080
```

## Kubernetes DNS

Kubernetes provides DNS-based service discovery through cluster DNS.

Instead of using a Service IP, an application can communicate through a service name.

This allows applications to find services without hardcoding IP addresses.

## Kubernetes Ingress

Ingress provides HTTP and HTTPS routing rules for external access to services.

Ingress itself is an API resource containing routing configuration. An Ingress Controller implements those rules, often using a load balancer or proxy.

Example:
```
Internet
   |
   v
External Load Balancer
   |
   v
Ingress Controller
   |
   |---- api.myapp.com/users
   |          |
   |          v
   |      User Service
   |
   |---- api.myapp.com/orders
              |
              v
          Order Service
```

Ingress Example:
```yml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: myapp-ingress
spec:
  rules:
    - host: api.myapp.com
      http:
        paths:
          - path: /users
            pathType: Prefix
            backend:
              service:
                name: user-service
                port:
                  number: 80
```

## CNI (Container Network Interface)

CNI is a specification and plugin ecosystem used to configure container networking.

In Kubernetes, the CNI implementation helps provide Pod networking.

Examples:
- Calico
- Cilium
- Flannel

CNI implementations may provide:
- Pod IP assignment
- Pod-to-Pod connectivity
- Routing
- Network policy enforcement
- Additional network features depending on the implementation

## Network Policies

Network Policies control which Pods can communicate with other Pods or external endpoints, subject to the networking implementation supporting them.

Example:
```
Frontend Pod
     |
     | Allowed
     v
Backend Pod
     |
     | Allowed
     v
Database Pod

Frontend Pod --------X--------> Database Pod
```

Network Policies can restrict communication based on:
- Pod selectors
- Namespace selectors
- IP address ranges
- Ports
- Ingress and egress direction
