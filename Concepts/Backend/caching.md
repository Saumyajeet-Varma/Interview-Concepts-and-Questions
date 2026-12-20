# Caching

Cashing is the process of temporarily storing frequently accessed data in a faster storage location so that future requests for the same data can be served more quickly, without repeatedly fetching it from the original source.

In simple words, caching means storing a copy of frequently used data for faster access in the future.

The storage location where thi data is stored is called **Cache**.

**Popular Caching Technologies**: Redis, Memcached, Cloudflare CDN

### Why do we need Caching ?

- **Improves Performance**: Data can be retrieved much faster from a cache than from slower storage systems like databases.
- **Reduces Database Load**: Frequently requested data doesn't need to be fetched from the database every time.
- **Reduces Response Time**: Applications can respond to user requests faster.
- **Reduces Network Calls**: Caching reduces repeated communication between different services and systems.
- **Improves Scalability**: Servers can handle more user requests because fewer requests need expensive processing.
- **Reduces Cost**: Fewer database queries and network operations can reduce infrastructure costs.

## Types of Caching

| Type | Description |
|---|---|
| In-memory caching | Stores data in RAM for faster access. |
| Browser caching | Stores images, CSS, JavaScript and other resources in the browser. |
| Database caching | Stores frequently accessed database results. |
| Application caching | Stores frequently used application data. |
| Distributed caching | Shares cached data across multiple application servers. |
| CDN caching | Stores content closer to users geographically. |

## Categories of Caching

The three broad categories are Hardware-level caching, Software-level caching, and Network-level caching.

### Hardware-Level Caching

Hardware-level caching is caching performed by physical computer hardware to improve the speed of data access and processing.

The CPU stores frequently or recently accessed data in small, extremely fast memory locations called CPU caches.

| Cache | Description |
|---|---|
| L1 Cache | Smallest and fastest CPU cache, located inside a CPU core. |
| L2 Cache | Larger than L1 but generally slower. |
| L3 Cache | Larger than L2 and often shared among CPU cores. |

### Software-Level Caching

Software-level caching is caching implemented through software to store frequently accessed data and avoid repeatedly executing expensive operations.

It can happen inside an application, database, operating system, or browser.

| Type              | Description                                             |
| ----------------- | ------------------------------------------------------- |
| Application Cache | Stores frequently used application data.                |
| Database Cache    | Stores frequently accessed database query results.      |
| Browser Cache     | Stores images, CSS, JavaScript and other resources.     |
| In-memory Cache   | Stores data in RAM for faster access.                   |
| Distributed Cache | Shares cached data across multiple application servers. |

Example: Flipkart

Suppose 10,000 users request the details of the same product.

Without caching:
- Application queries the database repeatedly.
- Database load increases.
- Response time may increase.
With caching:
- Application fetches product details from the database once.
- Stores them in Redis.
- Subsequent requests retrieve data from Redis.

### Network-Level Caching

Network-level caching stores copies of frequently requested content at intermediate locations in a network so that users can access the content faster without repeatedly requesting it from the original server.

| Type        | Description                                                          |
| ----------- | -------------------------------------------------------------------- |
| CDN Cache   | Stores content at geographically distributed edge servers.           |
| Proxy Cache | Stores copies of requested web resources in a proxy server.          |
| DNS Cache   | Temporarily stores DNS lookup results to avoid repeated DNS queries. |

Example: YouTube

Suppose users in India watch a popular video.

Without network caching:
- Requests may repeatedly travel to the original content server.
- Network latency can increase.
With CDN caching:
- Video content can be cached at an edge server closer to Indian users.
- Users can receive content from a nearby server.
- Latency and origin-server load are reduced.

## Cache Hit and Miss Ratio

These metrics help in measure cache effectiveness

**Hit Ratio:**

$$
\text{Hit Ratio} = \frac{\text{Cache Hits}}{\text{Total Requests}} \times 100
$$

**Miss Ratio:**

$$
\text{Miss Ratio} = \frac{\text{Cache Misses}}{\text{Total Requests}} \times 100
$$

Example:

Suppose an application receives 10,000 cache requests.

- Cache hits = 8,000
- Cache misses = 2,000

$$
\text{Hit Ratio} = \frac{8000}{10000} \times 100 = 80\%
$$

$$
\text{Miss Ratio} = \frac{2000}{10000} \times 100 = 20\%
$$

An 80% hit ratio means 80% of requests were served by the cache.

A higher hit ratio is often desirable, but it doesn't automatically mean the system is performing well. A cache might have a high hit ratio but still return outdated data or have high latency.

## Levels of Caching

Caching can be classified by where it occurs in the system.

| Level | Description | Example |
|---|---|---|
| Hardware-level | Cache implemented by hardware to reduce data access latency. | CPU L1, L2, L3 |
| Client-side | Cache stored on the user's device or client. | Browser Cache |
| Network-level | Cache content at intermediate network locations. | CDN, Proxy |
| Server-side | Cache stored within or alongside backend infrastructure. | Redis, JVM cache |
| Database-level | Cache database pages, query results, or frequently accessed data. | Database buffer pool, query cache |

Client-side and server-side caching are the two main categories commonly discussed in web application development.

## Client-Side Caching

Client-side caching means storing data on the client device so that repeated requests can be served without contacting the backend every time.

**Examples:**

- Browser cache
- Local storage
- Session storage
- IndexedDB
- Mobile application cache

### How It Works

Suppose a website contains a logo, CSS file, JavaScript bundle, and product images.

**First visit:**

1. Browser requests resources from the server.
2. Server returns the resources with caching headers.
3. Browser stores cacheable resources locally.

**Next visit:**

1. Browser checks its local cache and freshness rules.
2. If the resource is fresh, it reuses the cached copy.
3. If the resource needs validation, it may contact the server to check whether it has changed.
4. It downloads a new copy only when required.

### Advantages

- Reduces network requests.
- Improves page loading speed.
- Reduces server load.
- Reduces bandwidth usage.

### HTTP Caching Headers

```http
Cache-Control: max-age=3600
```

This allows a response to be considered fresh for one hour, subject to other cache directives and cache behavior.

```http
Cache-Control: no-cache
```

This allows storage but requires validation before reuse.

```http
Cache-Control: no-store
```

This instructs caches not to store the response.

> **Important:** `no-cache` does not mean "do not cache." `no-store` is the directive used to prohibit storage.

## Server-Side Caching

Server-side caching means storing frequently accessed data on the server side so backend requests can be served without repeatedly executing expensive operations.

**Examples:**

- Redis
- Memcached
- JVM in-memory cache such as Caffeine
- Application-level caches
- Database buffer pools

### How It Works

Suppose a user requests product details.

1. Request reaches the backend.
2. Backend checks the cache.
3. If data is available, return it.
4. If data is unavailable, fetch it from the database.
5. Store the data in the cache.
6. Return the response.

### Client-Side vs Server-Side Caching

| Feature | Client-Side | Server-Side |
|---|---|---|
| Storage | User's device | Backend infrastructure |
| Example | Browser Cache | Redis |
| Main benefit | Reduces client-server requests | Reduces database and processing load |
| Shared among users | Generally no | Can be shared |
| Data control | Client/browser manages reuse | Backend manages data and policy |
| Common use | Static resources | Product data, sessions, query results |

## Caching Strategies

A caching strategy defines **how data is loaded into the cache, how data is updated, and how the cache interacts with the original data source.**

Different strategies are used depending on read frequency, write frequency, consistency requirements, and system performance.

| Strategy | Read | Write | Main Advantage |
|---|---|---|---|
| Cache-Aside | App checks cache | App updates DB and invalidates cache | Flexible and simple |
| Read-Through | Cache loads missing data | Separate write policy | Simplifies reads |
| Write-Through | Read from cache | Cache and DB updated together | Better cache freshness |
| Write-Back | Read from cache | Cache first, DB later | Faster writes |

## Cache-Aside Pattern

Cache-Aside is also known as Lazy Loading in many backend caching discussions.

In this pattern, **the application is responsible for checking the cache, fetching data from the database on a cache miss, and populating the cache.**

### Read Flow

Suppose product ID 101 is requested.

1. Application checks Redis for `product:101`.
2. If found, Redis returns the product data.
3. If not found, application queries the database.
4. Database returns the product.
5. Application stores the product in Redis.
6. Application returns the response.

```java
public Product getProduct(Long id) {

    String key = "product:" + id;

    // 1. Check cache
    Product product = redis.get(key);

    if (product != null) {
        return product; // Cache Hit
    }

    // 2. Cache Miss: Query database
    product = productRepository.findById(id)
            .orElseThrow();

    // 3. Populate cache
    redis.set(key, product, 10, TimeUnit.MINUTES);

    // 4. Return product
    return product;
}
```

### Write Flow

Suppose the product price changes.

1. Update the product in the database.
2. Delete the corresponding Redis cache entry.
3. The next read fetches the latest database value.
4. The cache is populated with the new value.

```java
public void updateProduct(Product product) {

    productRepository.save(product);

    redis.delete("product:" + product.getId());
}
```

### Advantages

- Simple to implement.
- Cache stores only data that is actually requested.
- Works well with Redis.
- Application controls caching behavior.

### Disadvantages

- First request after cache miss is slower.
- Cache and database can temporarily become inconsistent.
- Frequently requested missing keys may cause database load spikes.

**Real-world use:** Product details, user profiles, product categories, and configuration data.

## Lazy Caching

Lazy caching means data is loaded into the cache only when it is first requested.

It is essentially the principle behind Cache-Aside.

| Cache-Aside | Lazy Caching |
|---|---|
| A complete application caching pattern | A lazy-loading behavior |
| Specifies cache and database interaction | Specifies when data is loaded into cache |
| Application checks cache and loads on miss | Data is populated only when needed |

**Example**

Suppose an e-commerce system has 10 lakh products.

If the system loads all products into Redis at startup, it may consume a lot of memory unnecessarily.

With lazy caching:

- Product A is requested → Load Product A into cache.
- Product B is requested → Load Product B into cache.
- Product C is never requested → No need to cache Product C.

This improves memory efficiency.

### Cache Stampede

Suppose a popular product's cache expires.

At the same moment, 1,000 users request it.

All 1,000 requests may see a cache miss and query the database simultaneously.

This is called a **Cache Stampede**.

Solutions include:

- Request coalescing or single-flight loading.
- Distributed locks where appropriate.
- Randomized TTLs to avoid synchronized expirations.
- Refreshing popular data before expiration.
- Serving stale data briefly when acceptable.

## Read-Through Caching

In Read-Through caching, the application requests data from the cache layer. If the data is missing, the cache layer itself fetches the data from the database and populates the cache.

### Flow

1. Application requests product data from cache.
2. Cache checks whether the product exists.
3. If found, it returns the product.
4. If missing, cache fetches the product from database.
5. Cache stores the product.
6. Cache returns the product to the application.

### Difference from Cache-Aside

| Cache-Aside | Read-Through |
|---|---|
| Application loads data on cache miss | Cache provider loads data on cache miss |
| Application controls DB retrieval | Cache layer abstracts retrieval |
| Redis commonly used with application-managed logic | Often used with cache systems or frameworks that support loader integration |

Redis by itself does not automatically perform read-through against your relational database. Your application or a caching framework must implement that behavior.

## Write-Through Caching

In Write-Through caching, the cache layer and the database are both updated as part of the write operation.

### Flow

1. Application requests a data update.
2. Cache layer updates the database.
3. Cache layer updates its cached copy.
4. Write operation completes.

### Advantages

- Cache is less likely to contain outdated data after a successful write.
- Subsequent reads can use the updated cache.
- Suitable for frequently read data that also requires reliable cache updates.

### Disadvantages

- Writes can be slower.
- Cache and database updates can still fail independently unless coordinated.
- Not every write requires data to remain in the cache.

> **Important:** Write-through does not automatically guarantee atomic consistency between Redis and a relational database. They are separate systems.

## Write-Back Caching (Write-Behind)

Write-Back caching updates the cache first and writes the change to the database asynchronously later.

### Flow

1. Application updates the cache.
2. Cache acknowledges the write.
3. The write is queued or recorded for later processing.
4. Database is updated asynchronously.

**Example**

Suppose a service receives 10,000 counter updates.

Instead of writing every update directly to the database, the system may accumulate or batch updates and persist them later.

### Advantages

- Faster write response times.
- Can reduce database write volume.
- Useful for high-throughput workloads.

### Disadvantages

- Data can be lost if cache changes are not safely persisted and the cache fails.
- Database may temporarily contain stale values.
- Requires reliable asynchronous persistence and recovery mechanisms.

> **Important:** Redis is not automatically a write-back cache for your database. This behavior requires application or infrastructure logic to persist cached changes safely.

## Cache Expiration

Cache expiration means cached data becomes invalid after a specified period.

This is commonly implemented using TTL.

### TTL — Time To Live

TTL specifies how long a cache entry is allowed to remain valid.

Example:

```text
Key: product:101
Value: {name: "Laptop", price: 60000}
TTL: 300 seconds
```

After 300 seconds, the entry expires and is no longer available as a valid cache entry.

### Why Do We Need Expiration?

- Prevents cached data from remaining stale indefinitely.
- Automatically removes temporary data.
- Limits how long old data can be served.
- Helps manage memory usage.

**Example in Redis**

```redis
SET product:101 "Laptop"
EXPIRE product:101 300
```

Or set the value and expiration together:

```redis
SET product:101 "Laptop" EX 300
```

This stores the value with a 300-second expiration.

### TTL Use Cases

| Data | Example TTL |
|---|---|
| Product details | 5–30 minutes |
| Product category data | 30 minutes–several hours |
| OTP | A few minutes |
| Session | Based on session policy |
| Frequently changing inventory | Short TTL or explicit invalidation |

*These are illustrative ranges, not universal production defaults. TTL should be selected based on freshness requirements, update frequency, and workload.*

#### Important Distinction

- TTL controls how long an entry remains valid.
- Eviction controls which entries are removed when memory or capacity constraints require it.

## Cache Eviction Strategies

Cache eviction is the process of removing cached entries to free memory or make room for new entries.

For example, suppose Redis has a memory limit of 1 GB and cache entries keep growing.

When memory reaches its configured limit, Redis may need to remove some entries according to its eviction policy.

### No Eviction

No Eviction means the cache does not remove existing keys to make room for new data when the configured memory limit is reached.

In Redis, this policy is called:

```redis
maxmemory-policy noeviction
```

When memory reaches the configured limit:

- Existing keys remain.
- Redis rejects memory-increasing writes with an error.
- Reads of existing keys continue to work.

> No eviction does not mean keys never expire. TTL-based expiration can still remove keys. It means Redis won't evict keys simply to make room for new data under memory pressure.

**Use case:** When automatic removal of cache entries is not acceptable, and the application must handle write failures.

### LRU — Least Recently Used

LRU means Least Recently Used.

The cache removes entries that have not been accessed for the longest time.

Example:

| Key | Last Access |
|---|---|
| A | 1 minute ago |
| B | 10 minutes ago |
| C | 2 minutes ago |

If memory is full and the cache must evict one entry, B is the least recently used.

**Idea:** Recently accessed data is more likely to be accessed again.

Use cases:

- Application caches.
- Product caches.
- Browser caching implementations.
- General workloads where recency is a useful signal.

### LFU — Least Frequently Used

LFU means Least Frequently Used.

The cache removes entries that have been accessed the fewest times.

Example:

| Key | Access Count |
|---|---:|
| A | 100 |
| B | 5 |
| C | 50 |

If the cache needs to evict one entry, B is the least frequently used.

**Idea:** Frequently accessed data is more valuable to retain.

Use cases:

- Popular product information.
- Frequently accessed configuration.
- Workloads with stable popularity patterns.

### LRU vs LFU

| Feature | LRU | LFU |
|---|---|---|
| Full form | Least Recently Used | Least Frequently Used |
| Based on | Last access time | Access frequency |
| Evicts | Least recently accessed | Least frequently accessed |
| Best for | Recent access patterns | Popularity patterns |
| Limitation | May evict popular but temporarily inactive data | May retain old popular data even when its popularity has changed |

### 12.4 TTL

TTL is Time To Live.

It removes entries after their validity period ends.

Example:

```text
product:101 → TTL 300 seconds
product:102 → TTL 600 seconds
product:103 → TTL 60 seconds
```

The entries expire according to their own expiration times.

**TTL is an expiration policy, not a frequency-based eviction policy like LRU or LFU.**

### Redis Eviction Policies

Redis provides multiple policies, including:

| Redis Policy | Description |
|---|---|
| `noeviction` | Reject memory-increasing writes when the memory limit is reached. |
| `allkeys-lru` | Evict least recently used keys across all keys. |
| `allkeys-lfu` | Evict least frequently used keys across all keys. |
| `allkeys-random` | Evict random keys across all keys. |
| `volatile-lru` | Evict least recently used keys among keys with expiration set. |
| `volatile-lfu` | Evict least frequently used keys among keys with expiration set. |
| `volatile-ttl` | Evict keys with the shortest remaining TTL among keys with expiration set. |
| `volatile-random` | Evict random keys among keys with expiration set. |

Redis's LRU and LFU policies are approximations rather than exact tracking of every access.

## 13. Cache Validation and Cache Invalidation

These are related but different concepts.

### Cache Validation

Cache validation means checking whether the cached data is still valid or matches the original source.

For example, the browser has a cached copy of an image.

The server can provide an ETag:

```http
ETag: "product-image-v1"
```

Later, the browser asks the server:

```http
If-None-Match: "product-image-v1"
```

If the resource has not changed, the server can return:

```http
304 Not Modified
```

The browser reuses the existing cached copy.

If the resource changed, the server returns the updated representation.

**Validation helps determine whether a cached copy can be reused.**

### Cache Invalidation

Cache invalidation means removing or marking cached data as invalid when the original data changes.

Example:

Product price changes from ₹50,000 to ₹55,000.

Old cache:

```text
product:101 -> price:50000
```

Database update:

```text
product:101 -> price:55000
```

If the old cache is not invalidated, users may continue seeing the old price.

A common solution is:

```java
productRepository.save(product);
redis.delete("product:" + product.getId());
```

The next request reloads the latest database value.

### Validation vs Invalidation

| Feature | Validation | Invalidation |
|---|---|---|
| Purpose | Check whether cached data is still valid | Make cached data unusable |
| Common method | ETag, Last-Modified | Delete cache entry |
| Used by | Browsers, HTTP caches, applications | Application and distributed cache systems |
| Example | HTTP 304 response | Redis DEL command |

### Common Invalidation Techniques

- TTL-based expiration.
- Explicit cache deletion.
- Updating the cache with new data.
- Versioned cache keys.
- Event-driven invalidation.
- Write-through updates.

### Cache Consistency Problem

Consider the following sequence:

1. Application updates database.
2. Application crashes before deleting the Redis entry.
3. Redis continues serving old data.

This creates stale cache data.

Solutions include:

- TTL as a fallback.
- Reliable invalidation events.
- Retry mechanisms.
- Outbox pattern for database updates and event publishing.
- Versioned data or cache keys.
- Appropriate consistency guarantees based on business requirements.

## DB Caching — Database-Level Caching

Database caching refers to caching mechanisms that improve database performance by reducing disk access or repeated query execution.

There are several different types.

### 14.1 Database Buffer Pool

A database buffer pool stores frequently accessed database pages in memory.

When a query needs a page:

1. Database checks whether the page is already in memory.
2. If present, it reads the page from memory.
3. Otherwise, it loads the page from storage into memory.

This reduces disk I/O.

Examples:

- MySQL InnoDB Buffer Pool.
- PostgreSQL shared buffers.

### 14.2 Query Result Caching

Query result caching stores the result of an expensive query so it can be reused.

Example:

```sql
SELECT category, COUNT(*)
FROM products
GROUP BY category;
```

If this query is expensive and frequently executed, caching its result in an application cache can avoid repeatedly calculating the same result.

Not every database automatically caches query results, and query-result caching is different from caching database pages.

### 14.3 Application-Level Database Cache

The application stores the result of database queries in Redis.

Example:

```text
GET product:101
```

If the product is cached, no SQL query is required.

### Database Cache vs Redis Cache

| Feature | Database Cache | Redis Cache |
|---|---|---|
| Location | Inside database system | Separate in-memory data store |
| Main purpose | Reduce database I/O | Reduce database requests and application latency |
| Example | InnoDB Buffer Pool | Redis |
| Managed by | Database engine | Application and Redis configuration |
| SQL query avoided? | Not necessarily | Usually yes on a cache hit |

## 15. Session Caching

Session caching means storing user session information in a cache so that authentication and user state can be accessed quickly.

A session represents information about a user's interaction with an application.

Example:

```text
session:abc123
```

Value:

```json
{
  "userId": 101,
  "role": "CUSTOMER",
  "loginTime": "2026-12-20T10:00:00"
}
```

### How It Works

1. User logs into the application.
2. Server creates a session.
3. Session data is stored in Redis.
4. User receives a session identifier, often in a cookie.
5. Subsequent requests include the session identifier.
6. Backend looks up session data in Redis.
7. User identity and session state are retrieved.

### Why Redis Is Useful for Session Caching

Suppose an application has five application servers.

If sessions are stored only in the memory of one server, the user may face problems when requests reach another server.

With Redis:

- All servers can access shared session data.
- User sessions survive individual application-server restarts, assuming Redis remains available and data is preserved.
- Session expiration can be managed centrally.
- Application servers can remain stateless regarding session storage.

> **Important:** Session IDs are sensitive credentials. Secure cookie handling, HTTPS, session expiration, access control, and protection against session hijacking are essential.

## 16. API Caching

API caching means caching responses from an API so that repeated requests can return the same response without performing the entire underlying operation.

An API provides product categories:

```http
GET /api/categories
```

Suppose categories rarely change.

**Without caching:**

- Every request queries the database.
- Application performs the same processing.
- Database load increases.

**With caching:**

- First request fetches category data.
- Response is cached.
- Subsequent requests return cached data.

### API Caching Locations

| Location | Description |
|---|---|
| Client cache | Browser or mobile app stores API response. |
| CDN cache | Caches eligible HTTP responses at edge locations. |
| Reverse proxy cache | Caches responses before they reach the backend. |
| Application cache | Backend caches API response data in Redis. |

### API Caching Considerations

- HTTP method and cacheability.
- Query parameters.
- Authentication.
- User-specific data.
- Cache-Control headers.
- TTL.
- Cache invalidation.
- Response consistency.

> **Important:** API caching must account for the request's identity and parameters. A response for one user must not be served to another user if the data is private or personalized.

## 17. Redis — Complete Explanation

Now that we understand caching concepts, let's learn Redis and how it fits into backend architecture.

### 17.1 What Is Redis?

**Redis is an in-memory data store that stores data in memory for fast access and supports multiple data structures, persistence, replication, and configurable eviction policies.**

Redis is commonly used as:

- Cache
- Session store
- Distributed data store
- Rate limiter
- Leaderboard
- Temporary data store
- Message and event processing infrastructure

Redis stands for **Remote Dictionary Server**.

### Why Is Redis Fast?

Redis is fast primarily because:

1. It serves data from memory rather than requiring disk access for every request.
2. It uses efficient data structures.
3. Its command processing is designed to minimize overhead.
4. Its core command execution is generally single-threaded, which avoids many forms of locking and coordination overhead. Modern Redis can also use additional threads for tasks such as I/O and background operations.
5. It supports efficient network communication and pipelining.

Redis is not necessarily faster than every other system in every workload, but it is very effective for low-latency data access.

### 17.2 Redis Architecture

A typical backend architecture looks like this:

```text
             Client
               |
               v
        Application Server
               |
               v
          Redis Cache
           /      \
       Hit        Miss
        |           |
        v           v
     Return      Database
                   |
                   v
              Store in Redis
                   |
                   v
               Return Data
```

Redis acts as a fast storage layer between the application and the database.

### 17.3 How Redis Works Internally

#### Step 1: Redis Stores Data in Key-Value Format

Example:

```redis
SET product:101 "Laptop"
```

| Component | Value |
|---|---|
| Key | `product:101` |
| Value | `Laptop` |

Redis can store more complex data using different data structures.

#### Step 2: Redis Stores Data in Memory

When you execute:

```redis
SET user:101 "Rahul"
```

Redis stores the key and value in its in-memory data structures.

When you execute:

```redis
GET user:101
```

Redis looks up the key and returns the associated value.

#### Step 3: Redis Processes Commands

Redis clients send commands over a network connection.

For example:

```redis
GET product:101
```

Redis processes the command and returns the result.

The application receives the result and uses it to construct its API response.

#### Step 4: Redis Manages Expiration

You can configure expiration for keys.

```redis
SET product:101 "Laptop" EX 300
```

This creates a key with a 300-second expiration.

Redis tracks expiration and removes expired keys using mechanisms such as passive expiration when keys are accessed and active expiration through periodic sampling.

#### Step 5: Redis Manages Memory

Redis uses memory to store data.

When memory usage reaches a configured limit, its eviction policy determines whether and which keys can be removed.

For example:

```redis
maxmemory 1gb
maxmemory-policy allkeys-lru
```

This configures Redis with a 1 GB memory limit and an approximate least-recently-used eviction policy across all keys.

#### Step 6: Redis Can Persist Data

Although Redis is primarily an in-memory data store, it supports persistence.

| Mechanism | Description |
|---|---|
| RDB | Creates snapshots of Redis data at particular points in time. |
| AOF | Records write operations so data can be reconstructed by replaying them. |

Persistence helps recover data after restarts, but it does not automatically guarantee zero data loss. Durability depends on configuration and operational conditions.

## 18. Redis Data Structures

Redis supports several data structures.

| Data Structure | Use Case | Example |
|---|---|---|
| String | Simple key-value caching | Product details |
| Hash | Store fields of an object | User profile |
| List | Queue-like operations | Task queue |
| Set | Unique values | Unique visitors |
| Sorted Set | Ranking and score-based ordering | Leaderboard |
| Stream | Event and message processing | Event stream |

### Redis String

```redis
SET user:101 "Rahul"
GET user:101
```

### Redis Hash

```redis
HSET user:101 name "Rahul" age 25
HGET user:101 name
HGETALL user:101
```

### Redis Sorted Set

```redis
ZADD leaderboard 100 Rahul
ZADD leaderboard 200 Amit
ZREVRANGE leaderboard 0 9 WITHSCORES
```

This can be used to retrieve the top 10 users by score.

## 20. How All These Topics Fit Together

This is the conceptual hierarchy.

```text
Caching Fundamentals
    |
    |-- Cache Hit
    |-- Cache Miss
    |-- Hit Ratio
    |
    v
Levels of Caching
    |
    |-- Hardware
    |-- Client-Side
    |-- Network-Level
    |-- Server-Side
    |-- Database-Level
    |
    v
Caching Strategies
    |
    |-- Cache-Aside
    |      |
    |      |-- Lazy Loading
    |
    |-- Read-Through
    |-- Write-Through
    |-- Write-Back
    |
    v
Cache Lifecycle and Management
    |
    |-- TTL / Expiration
    |-- Eviction
    |      |-- No Eviction
    |      |-- LRU
    |      |-- LFU
    |
    |-- Validation
    |-- Invalidation
    |
    v
Caching Use Cases
    |
    |-- DB Caching
    |-- Session Caching
    |-- API Caching
    |
    v
Redis
    |
    |-- Data Structures
    |-- Memory Management
    |-- Expiration
    |-- Eviction
    |-- Persistence
    |
    v
Backend Implementation
    |
    |-- Java
    |-- Spring Boot
    |-- Redis
    |-- SQL Database
```
