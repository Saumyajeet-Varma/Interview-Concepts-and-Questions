# Task Queuing and Scheduling

Task queuing and scheduling is a system design technique used to manage, organize, and execute tasks asynchronously.

Instead of executing every task immediately when a request arrives, the system places tasks into a queue and processes them using workers according to scheduling rules.

This helps handle large workloads, improve system reliability, and prevent services from becoming overloaded.

**Enqueue**: Pushing a new item into the queue.

**Dequeue**: Taking an item out of the queue.

**Example**

Suppose an e-commerce application like Flipkart needs to perform the following operations when a user places an order:
- Process the payment.
- Send an order confirmation email.
- Send an SMS notification.
- Update analytics.
- Generate an invoice.
Payment processing may need to happen immediately, but sending emails, SMS notifications, and updating analytics can happen asynchronously.

These background tasks can be placed in a task queue and processed by workers.

```
        Application
            |
            v
      Create a Task
            |
            v
       Task Queue
            |
      +-----+-----+
      |     |     |
      v     v     v
   Worker  Worker Worker
      |     |     |
      v     v     v
   Execute Tasks
            |
            v
       Task Result
```

#### Key benefits:
- Handles large numbers of tasks efficiently.
- Separates task creation from task execution.
- Supports asynchronous processing.
- Improves fault tolerance.
- Allows horizontal scaling by adding more workers.
- Helps manage workload during traffic spikes.

## Use of Task Queuing

Task queuing is useful when a task does not need to be completed immediately as part of the user's request.

It allows the application to accept a request quickly and process the remaining work in the background.

### Asynchronous Processing

Tasks can execute in the background without blocking the main application.

**Example**: After placing an order, the user receives an immediate confirmation while the email is sent asynchronously.

### Load Management

When many requests arrive simultaneously, tasks can wait in a queue instead of overwhelming the application.

**Example**: During a major sale, thousands of orders generate notification tasks. The queue stores them until workers can process them.

### Improved Reliability

If a worker fails while executing a task, the system can retry the task or assign it to another worker.

### Scalability

More workers can be added to process tasks faster when the workload increases.

### Workload Isolation

Slow background operations do not directly affect the response time of the main application.

### Common Use cases

| Use Case         | Background Task                           |
|------------------|-------------------------------------------|
| E-commerce       | Sending order confirmation emails         |
| Social Media     | Processing uploaded images and videos     |
| Banking          | Generating transaction reports            |
| Healthcare       | Sending appointment reminders             |
| Data Engineering | Processing large datasets                 |
| Notifications    | Sending emails, SMS, and push notifications |

## Job Scheduling

Job scheduling is the process of deciding when a task should execute, how frequently it should execute, and under what conditions it should execute.

A scheduler manages the execution of jobs based on predefined rules such as time, priority, dependencies, or system availability.

### Types of Job Scheduling

#### Time-Based SCheduling
Jobs execute at a specific time or interval.

Example:
- Send a daily report at 9:00 AM.
- Run a database backup every night.
- Delete expired sessions every hour.

#### Periodic Scheduling
Jobs execute repeatedly after a fixed interval.

**Example**
```
Every 5 minutes:
    Check pending payments
```

#### Event-Based Scheduling
Jobs execute when a particular event occurs.

**Example**
```
When a new order is placed:
    Schedule invoice generation
```

#### Dependency-Based Scheduling
A job executes only after its required preceding jobs are completed.

**Example**
```
Download Data
     |
     v
Process Data
     |
     v
Generate Report
```

### Scheduler vs Task Queue

| Task Queue                         | Job Scheduler                         |
|------------------------------------|---------------------------------------|
| Stores tasks waiting for execution | Decides when jobs should execute      |
| Manages pending work               | Manages execution timing and rules    |
| Workers consume tasks              | Scheduler triggers or dispatches jobs |
| Example: RabbitMQ                  | Example: Quartz Scheduler             |

## Components of a Task Queue

A task queue system generally consists of the following components.
- Producer
- Task Queue
- Message Broker
- Worker
- Scheduler
- Task Storage
- Result Storage
- Dead Letter Queue (DLQ)

### Producer

A producer is the component that creates tasks and sends them to the queue.

**Example**:

An order service creates a task to send an order confirmation email.

```
Order Service → Create Email Task
```

### Task Queue

A task queue stores tasks until they are ready to be processed by workers.

Tasks may wait in the queue because:
- Workers are busy.
- The system has received too many requests.
- Tasks have been scheduled for later execution.

**Example**:

```
Queue:
    Task 1: Send Email
    Task 2: Generate Invoice
    Task 3: Send SMS
```

### Message Broker

A message broker manages the communication between producers and consumers and helps deliver messages or tasks.

It may support:
- Message delivery.
- Queue management.
- Acknowledgments.
- Message persistence.
- Routing.
- Retry mechanisms.

**Examples**:
- RabbitMQ
- Apache Kafka
- Redis

### Worker

A worker is a process or service responsible for executing tasks taken from the queue

**Example**:

```
Worker 1 → Send Email
Worker 2 → Generate Invoice
Worker 3 → Send SMS
```

Multiple workers can process different tasks simultaneously.

### Scheduler

The scheduler determines when a task should be executed.

It may enqueue tasks immediately or at a specific time.

**Example**:

```
Schedule:
    Send reminder at 10:00 AM tomorrow
```

### Task Storage

Task storage maintains task information and execution status.

A task may have the following states:

| Status    | Description                          |
|-----------|--------------------------------------|
| Pending   | Task is waiting for execution       |
| Scheduled | Task is planned for future execution |
| Running   | Task is currently executing          |
| Completed | Task executed successfully            |
| Failed    | Task execution failed                |
| Retrying  | Task is being attempted again        |

Task storage may also contain:
- Task ID.
- Task payload.
- Creation time.
- Execution time.
- Retry count.
- Error information.

### Result Sotrage

Result storage keeps the output produced by a task.

**Example**:

A report generation task may store the generated report's location or a summary of its execution.

### Dead Letter Queue (DLQ)

A Dead Letter Queue stores tasks that have failed repeatedly and cannot be processed successfully.

Instead of retrying a task forever, the system moves it to the DLQ for investigation or manual processing.

**Example**:

```
Email Task
    |
    v
Retry 1 → Failed
    |
    v
Retry 2 → Failed
    |
    v
Retry 3 → Failed
    |
    v
Dead Letter Queue
```

## Flow of Task Dependency

Task dependency refers to a relationship in which one task must be completed before another task can begin.

In a task processing system, dependencies help maintain the correct execution order of tasks.

**Example**:

Consider an e-commerce order processing system.

The tasks are:
- Task A: Verify payment.
- Task B: Generate invoice.
- Task C: Prepare shipment.
- Task D: Send shipping notification.

The dependencies are:
- Invoice generation depends on payment verification.
- Shipment preparation depends on invoice generation.
- Shipping notification depends on shipment preparation.

```
       Verify Payment
             |
             v
      Generate Invoice
             |
             v
      Prepare Shipment
             |
             v
   Send Shipping Notification
```

### Parallel Task Dependencies

Not all tasks need to execute sequentially.

Suppose after payment verification, the system needs to:
- Generate an invoice.
- Send an order confirmation email.
- Update analytics.
These tasks can execute in parallel.

```
           Verify Payment
                 |
        +--------+--------+
        |        |        |
        v        v        v
     Invoice   Email   Analytics
        |        |        |
        +--------+--------+
                 |
                 v
          Prepare Shipment
```

### Dependency Types

| Type        | Description                                              |
|-------------|----------------------------------------------------------|
| Sequential  | Tasks execute one after another                          |
| Parallel    | Independent tasks execute simultaneously                 |
| Conditional | A task executes only if a condition is satisfied         |
| Fan-out     | One task triggers multiple tasks                         |
| Fan-in      | Multiple tasks must complete before the next task starts |

### Directed Acyclic Graph (DAG)

A DAG is a graph used to represent task dependencies.
- Nodes represent tasks.
- Edges represent dependencies.
- A task can execute when all its required predecessor tasks have completed.
- A valid DAG has no circular dependencies.

**Example**:

```
Task A ──→ Task B
   |
   v
Task C ──→ Task D
```

DAG-based execution is commonly used in data pipelines, workflow engines, and distributed job processing systems.

## Task Groups

A task group is a collection of related tasks that are managed or executed together as part of a larger workflow.

Task groups help organize complex operations into smaller logical units.

**Example**:

Suppose an e-commerce application processes a new order.

The order processing workflow can be divided into task groups:

```
Order Processing
       |
       +----------------------+
       |                      |
       v                      v
Payment Task Group      Notification Group
       |                      |
       v                      v
Verify Payment          Send Confirmation
Capture Payment        Send SMS
       |                      |
       +----------+-----------+
                  |
                  v
           Fulfillment Group
                  |
                  v
           Prepare Shipment
```

### Benefits of Task Groups
- **Logical Organization**: Related tasks are grouped together for easier management.
- **Parallel Execution**: Independent tasks within a group can execute simultaneously.
- **Dependency Management**: The system can define dependencies between groups.
- **Monitoring**: The execution status of a group can be tracked.
- **Failure Handling**: The system can define how failures in one task affect the rest of the group.

### Common Task Group Execution Patterns

| Pattern           | Description                                      |
|-------------------|--------------------------------------------------|
| Sequential Group  | Tasks execute one after another                  |
| Parallel Group    | Tasks execute simultaneously                     |
| Fan-out/Fan-in    | Multiple tasks execute in parallel, then combine |
| Conditional Group | Tasks execute depending on a condition           |

### Types of Tasks

- **One-off tasks**: Something happens in the request-response lifecycle, and you want to trigger a single background function. 
- **Recurring tasks**: Tasks executed periodically at fixed intervals.
- **Chain tasks**: Tasks with a parent-child relationship - a girarchy. A child task can only be triggered after its parent task completes successfully. That's what "chain" means - trigger only when the parent is done or successful.
- **Batch tasks**: One task triggers many tasks. Example: Mass report delivery, "Delete account" in a SaaS.

## Retries in Task Queues

Retries in task queues refer to the process of executing a failed task again in an attempt to complete it successfully.

In distributed systems, tasks may fail because of temporary problems such as:
- Network failures.
- Database connection issues.
- External API timeouts.
- Service unavailability.
- Temporary resource shortages.

Instead of permanently failing a task after the first attempt, the system can retry it.

**Example**:

Suppose an application needs to send an email using an external email service.

```
Send Email
    |
    v
Attempt 1 → Failed
    |
    v
Attempt 2 → Failed
    |
    v
Attempt 3 → Success
    |
    v
Task Completed
```

> The task is marked as completed once an attempt succeeds.

### Retry Strategies

#### Immediate Retry

The task is retried immediately after failure.

```
Attempt 1 → Failed
Attempt 2 → Immediately
```

Use case: Temporary errors that are likely to disappear quickly.

Problem: Repeated immediate retries can overload an already struggling service.

#### Fixed Delay Retry

The system waits for a fixed amount of time before retrying.

```
Attempt 1 → Failed
Wait 5 Seconds
Attempt 2 → Failed
Wait 5 Seconds
Attempt 3
```

Use case: Services that need a short recovery period.

#### Exponential Backoff

The waiting time increases exponentially after each failure.

| Attempt | Retry Delay |
|---------|-------------|
| 1       | 1 second    |
| 2       | 2 seconds   |
| 3       | 4 seconds   |
| 4       | 8 seconds   |
| 5       | 16 seconds  |

Formulae:

$$
Delay = InitialDelay \times 2^{RetryCount}
$$

Use case: External APIs, distributed services, and network operations.

It reduces unnecessary requests to an overloaded service.

#### Exponential Backoff with Jitter
Jitter introduces a random variation into the retry delay.

```
Retry 1 → 1.2 seconds
Retry 2 → 2.7 seconds
Retry 3 → 4.3 seconds
Retry 4 → 7.6 seconds
```

This prevents many workers from retrying simultaneously and overwhelming the same service.

### Maximum Retry Limit

A task should not retry indefinitely.

```
Maximum Retries = 3

Attempt 1 → Failed
Attempt 2 → Failed
Attempt 3 → Failed

Move Task to Dead Letter Queue
```

The maximum retry count helps control resource usage and prevents infinite execution loops.

### Retry vs Dead Letter Queue

| Retry                            | Dead Letter Queue                                  |
|----------------------------------|----------------------------------------------------|
| Attempts to recover from failure | Stores tasks that cannot be processed successfully |
| Used for temporary failures      | Used after retry limits or permanent failures       |
| Task is executed again           | Task is isolated for investigation                 |
| Can happen automatically         | Often requires monitoring or manual intervention   |

## Design Consideration

These are the things you must account for when working with task queues at scale - thousands of users, a large platform.

### Idempotency

Design tasks so they can be safely executed multiple times without causing side effects.

Why: retries are guaranteed to happen. If a task half-completed and then failed, the retry must not double-apply its effects.

Concrete example from the delete-account task: you're walking the user's entities and removing them or setting them to null. Wrap all of that in a single transaction. If something fails partway — a database error, an external API call fetching user data, anything — you can perform a custom (manual) rollback. Then, when the queue retries, the task starts from scratch at 0% completion with no leftover damage

### Error Handling

Have robust and extensive error handling in place — especially important in task management systems, because everything happens in a different process. You must not miss bottlenecks or edge cases. Specifically: catch errors, log them, and retry failed tasks.

### Monitoring

You need a complete view of your task system's status at all times. Track:
- How many tasks are currently in the queue
- How many succeeded
- How many failed
- What the dominant reasons for failure are — external service? internal error ?

Tooling named: Prometheus for metrics and Grafana for dashboards. The technique is metrics instrumentation - whenever an event/trigger happens, emit a new metric and push it into a metrics stack, then visualize it. Metrics also need persistence to disk and replication.

### Scalability

Design so you can scale consumers horizontally. If your user base spikes and doubles, you should be able to add more consumer nodes - not rewrite anything - so processing stays as responsive as before.

### Ordering

If your tasks must execute in a specific order, verify that your library, framework, or task queue actually supports ordered delivery. Not all do.

### Rate limiting

If your tasks call external services, implement proper rate limiting. Reasons:
- To avoid overloading the third-party service
- Those services charge you per API call
- They impose their own rate limits, which you must stay under
