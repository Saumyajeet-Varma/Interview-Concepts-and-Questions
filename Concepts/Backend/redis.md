# Redis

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

# Why Is Redis Fast ?

Redis is fast primarily because:
1. It serves data from memory rather than requiring disk access for every request.
2. It uses efficient data structures.
3. Its command processing is designed to minimize overhead.
4. Its core command execution is generally single-threaded, which avoids many forms of locking and coordination overhead. Modern Redis can also use additional threads for tasks such as I/O and background operations.
5. It supports efficient network communication and pipelining.

Redis is not necessarily faster than every other system in every workload, but it is very effective for low-latency data access.

# Redis Architecture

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

# How Redis Works Internally

### Step 1: Redis Stores Data in Key-Value Format

Example:

```redis
SET product:101 "Laptop"
```

| Component | Value |
|---|---|
| Key | `product:101` |
| Value | `Laptop` |

Redis can store more complex data using different data structures.

### Step 2: Redis Stores Data in Memory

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

### Step 3: Redis Processes Commands

Redis clients send commands over a network connection.

For example:

```redis
GET product:101
```

Redis processes the command and returns the result.

The application receives the result and uses it to construct its API response.

### Step 4: Redis Manages Expiration

You can configure expiration for keys.

```redis
SET product:101 "Laptop" EX 300
```

This creates a key with a 300-second expiration.

Redis tracks expiration and removes expired keys using mechanisms such as passive expiration when keys are accessed and active expiration through periodic sampling.

### Step 5: Redis Manages Memory

Redis uses memory to store data.

When memory usage reaches a configured limit, its eviction policy determines whether and which keys can be removed.

For example:

```redis
maxmemory 1gb
maxmemory-policy allkeys-lru
```

This configures Redis with a 1 GB memory limit and an approximate least-recently-used eviction policy across all keys.

### Step 6: Redis Can Persist Data

Although Redis is primarily an in-memory data store, it supports persistence.

| Mechanism | Description |
|---|---|
| RDB | Creates snapshots of Redis data at particular points in time. |
| AOF | Records write operations so data can be reconstructed by replaying them. |

Persistence helps recover data after restarts, but it does not automatically guarantee zero data loss. Durability depends on configuration and operational conditions.

# Redis Data Structures

Redis supports several data structures.

| Data Structure | Redis Commands | Use Case                          |
|----------------|----------------|-----------------------------------|
| String         | GET, SET, INCR | Cache, counters                   |
| Hash           | HGET, HSET     | User or object properties         |
| List           | LPUSH, RPOP    | Queue-like processing             |
| Set            | SADD, SMEMBERS | Unique values                     |
| Sorted Set     | ZADD, ZRANGE   | Leaderboards, time-based ordering |
| Stream         | XADD, XREAD    | Event processing                  |

## Redis String

```redis
SET user:101 "Rahul"
GET user:101
```

## Redis Hash

```redis
HSET user:101 name "Rahul" age 25
HGET user:101 name
HGETALL user:101
```

## Redis Sorted Set

```redis
ZADD leaderboard 100 Rahul
ZADD leaderboard 200 Amit
ZREVRANGE leaderboard 0 9 WITHSCORES
```

This can be used to retrieve the top 10 users by score.

# Redis Rate Limiting

Rate limiting is a technique used to restrict how many requests a client can make within a given time period.

For example, suppose an API allows:
- 100 requests per user
- Per minute
- After exceeding the limit, additional requests are rejected until the limit resets

This protects your backend from:
- API abuse
- Excessive traffic
- Brute-force login attempts
- Accidental infinite loops in clients
- Database overload
- Expensive API calls

## Implememnting a Redis Rate Limiter

Let's implement a simple fixed-window rate limiter.

**Requirement**

```
User ID: 101
Limit: 5 requests
Window: 60 seconds
```

**Redis key**: `rate_limit:user:101`
**Redis value**: `5`
**Redis TTL**: `60 seconds`

**Redis Commands**
- First request: `INCR rate_limit:user:101`
- Output: `1`
- Then set expiry: `EXPIRE rate_limit:user:101 60`
- Second request: `INCR rate_limit:user:101`
- Output: `2`

> The counter increaments for every request. When the counter exceeds 5, reject the request.

**Algorithm**
```java
import java.time.Duration;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.stereotype.Service;

@Service
public class RateLimiterService {

    private final StringRedisTemplate redisTemplate;

    public RateLimiterService(StringRedisTemplate redisTemplate) {
        this.redisTemplate = redisTemplate;
    }

    public boolean allowRequest(String userId) {

        String key = "rate_limit:user:" + userId;

        Long count = redisTemplate.opsForValue().increment(key);

        if (count == 1) {
            redisTemplate.expire(key, Duration.ofSeconds(60));
        }

        if (count <= 5) {
            return true;
        }

        return false;
    }
}
```
 
## Different Rate Limiting Algorithms

| Algorithm              | Working                                                   | Advantage                | Limitation                  |
|------------------------|-----------------------------------------------------------|---------------------------|------------------------------|
| Fixed Window           | Counts requests in a fixed time interval                 | Simple and efficient      | Burst near window boundary  |
| Sliding Window Log     | Stores timestamps of requests                             | Accurate                  | Higher memory usage          |
| Sliding Window Counter | Combines current and previous window counts               | Smooths boundary bursts   | Approximation                |
| Token Bucket           | Tokens replenish over time; each request consumes a token | Allows controlled bursts  | More complex implementation  |
| Leaky Bucket           | Processes requests at a controlled rate                   | Smooth traffic             | Can introduce queueing or delay |

# Redis Sentinel

Redis Sentinel is a high-availability system that monitors Redis servers and automatically performs failover when Redis master becomes unavailable.

It provides:
- Monitoring
- Failure detection
- Automatic failover
- Service discovery
- Configuration updates for Redis clients

Sentinel is used with Redis replication when you want automatic recovery from master failure without using Redis Cluster.

## Why do we need Sentinel ?

Imagine your backend uses Redis for caching and rate limiting. You have one master instance and one replica, the replica maintains a copy of the master's data. But what happens if the master crashes ?

Withoout Sentinel:
- The replica still exists.
- The replica may have the latest data, or may be slightly behind.
- Someone or some system must promote it to become the new master.
- Applications must be configured to connect to the new master.

This creates operational problems and possible downtime. 

Sentinel automates much of this recovery process.

## Redis Sentinel Architecture

A typical deployment contains:
- 1 Redis master
- 2 Redis replicas
- 3 Sentinel instances

Sentinel instances monitor the master and replicas and coordinate decisions about failure and recovery.

The three Sentinels are separate processes and should ideally run on separate machines or failure domains, so a single machine failure doesn't take out all of them.

## How Sentinel Works

Let's understand the process step by step.

**Step 01: Monitoring**

Sentinels continuously check the Redis master.
```
Sentinel 1 ──> Redis Master
Sentinel 2 ──> Redis Master
Sentinel 3 ──> Redis Master
```

They use health checks, including PINGs, to determine whether the master is reachable.

**Step 02: Master failure**

Suppose the Redis master crashes.
```
Redis Master: DOWN
Replica 1: UP
Replica 2: UP
```

Sentinel begin detecting the failure.

**Step 03: Subjective Down (SDOWN)**

A Sentinel individually believes that the master is down. This is called **SDOWN**.

It means Sentinel 1 thinks master is down. But one Sentinel alone does not necessarily have enough evidence to initiate failover.

**Step 04: Objective Down (ODOWN)**

Multiple Sentinels agree that the master is unavailable. This is called **ODOWN**.

If **quorum** is reached, the master can now be considered objectively down, triggering the failover process.

**Step 05: Leader election and failover authorization**

One Sentinel is elected to coordinate the failover.

It must obtain authorization from a majority of Sentinels. This prevents a minority of Sentinels from independently performing conflicting failovers.

**Step 06: Replica Promotion**

Sentinel selects an eligible replica nad promotes it to master.

```
Before:

Master
  |
  +-- Replica 1
  +-- Replica 2

After:

New Master = Replica 1
  |
  +-- Replica 2
```

**Step 07: Reconfiguration**

The remaining replicas are configured to replicate from the new master.

Clients discover the new master through Sentinel and reconnect.

The whole process is called **Automatic Failover**.

## Sentinel Quorum

Quorum is the minimum number of Sentinel instances that must agree that a Redis master is unreachable for it to be considered objectively down.

Example: Let say Sentinels = 3 and Quorum = 2, Then if 2 Sentinels agree that the master is down. The quorum is reached.

However, quorum and failover authorization are two different things.

| Concept | Meaning                                                   |
|---------|-----------------------------------------------------------|
| Quorum  | Number of Sentinels required to agree that master is down |
| Majority | Number of Sentinel votes needed to authorize failover     |

With three Sentinels and quorum 2, two Sentinels can detect ODOWN, and a majority of two can authorize failover.

With five Sentinels and quorum 2, two can detect ODOWN, but failover still requires authorization from a majority of three.

## Redis Sentinel Configuration

Example Sentinel configuration:

```
port 26379

sentinel monitor mymaster 127.0.0.1 6379 2

sentinel down-after-milliseconds mymaster 5000

sentinel failover-timeout mymaster 60000

sentinel parallel-syncs mymaster 1
```

| Configuration                  | Meaning                                                                       |
|--------------------------------|-------------------------------------------------------------------------------|
| `port 26379`                   | Sentinel listens on this port                                                 |
| `monitor mymaster ... 2`        | Monitor Redis master with quorum 2                                            |
| `down-after-milliseconds 5000` | Consider master down after the configured period without successful responses |
| `failover-timeout 60000`       | Failover timing and retry control                                             |
| `parallel-syncs 1`             | Reconfigure one replica at a time during failover                             |

> Redis Sentinel's default port is 26379. Redis itself commonly listens on port 6379.

## Redis Sentinel vs Redis Cluster

Sentinel is for monitoring, discovery, and failover of a non-clustered Redis deployment. Redis Cluster additionally partitions data across multiple master nodes.

| Feature                              | Redis Sentinel        | Redis Cluster                       |
|--------------------------------------|-----------------------|-------------------------------------|
| Main Purpose                         | High availability     | High availability and data sharding |
| Data Partitioning                    | No automatic sharding | Yes                                 |
| Master and Replicas                  | Supported             | Supported per shard                 |
| Automatic Failover                   | Yes                   | Yes                                 |
| Scaling Data Across Multiple Masters | Not provided          | Supported                           |
| Application Complexity               | Relatively simpler    | More complex                        |

# Quick points on Redis Rate limiting and Sentinels

| Question                                             | Key Concept                                          |
|------------------------------------------------------|------------------------------------------------------|
| Why use Redis for rate limiting?                     | Fast shared counters, atomic operations, TTL         |
| Why not use a local counter?                         | Multiple instances have independent counters         |
| What is Redis Sentinel?                              | Monitoring and automatic failover                    |
| What is SDOWN?                                       | One Sentinel suspects master is down                 |
| What is ODOWN?                                       | Enough Sentinels agree master is down                |
| What is quorum?                                      | Threshold for agreeing on master failure             |
| What is majority?                                    | Votes required to authorize failover                 |
| What is a Redis replica?                             | Copy of the primary's data                            |
| Does Sentinel shard Redis data?                      | No                                                   |
| What is the difference between Sentinel and Cluster? | Sentinel handles HA; Cluster also supports sharding  |
| Can Redis rate limiting lose counts during failover? | Yes, asynchronous replication can lose recent writes |
| How to make increment and expiry atomic?             | Redis Lua script                                     |