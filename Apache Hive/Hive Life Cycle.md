# Hive Life Cycle

*Hive architecture and the lifecycle of a SQL query*

This diagram is extremely important because it shows how Hive transforms a SQL query into distributed work using Hadoop.

I want you to understand not just what each component does, but **why it exists, what information it receives, what it sends back, and how the components cooperate.**

Let's start with the big picture.

## 1. First, understand the architecture

The diagram divides the architecture into two major systems:

- **Hive:** Accepts SQL queries, understands them, plans their execution, and manages the query lifecycle.
- **Hadoop:** Provides the infrastructure for executing distributed jobs and storing data.

```text
Beeline → HiveServer2 → Driver ──requests plan──→ Compiler ⇄ Metastore
                          │                         │
                          ├←──── execution plan ────┘
                          ↓
                    Execution Engine → Hadoop execution framework
                          ↑                    │
                          │                 Workers consult the NameNode
                          │                 and read blocks from DataNodes
                          └───── results ──────┘
Results return through the Driver to the client.
```

Imagine a company has 10 TB of customer transaction data stored in HDFS.

An analyst submits:

```sql
SELECT
    customer_id,
    SUM(amount) AS total_spent
FROM transactions
GROUP BY customer_id;
```

The question is:

How does Hive turn this SQL statement into work that multiple machines can execute?

That's exactly what the eight numbered steps in your diagram explain.

Before following those steps, let's understand the components.

## 2. Understand every component first

### A. Hive components

**1. UI — User Interface**

(Entry point)

This is how users communicate with Hive.

Examples:

- Hive CLI (legacy).
- Beeline.
- Web interfaces.
- Applications using the Thrift interface.

You write SQL here and receive the results.

---

**2. Driver**

(Query coordinator)

The Driver manages the lifecycle of a query.

Its responsibilities include:

- Receiving the SQL statement.
- Initiating compilation.
- Managing the execution plan.
- Coordinating execution.
- Tracking query status.
- Returning results to the user.

Think of it as the coordinator of the Hive query.

---

**3. Compiler**

(SQL understanding and planning)

The Compiler translates HiveQL into an execution plan.

It performs several operations:

- Parsing: Is the SQL syntax valid?
- Semantic analysis: Do the tables and columns exist? Are the data types compatible?
- Metadata lookup: What is the schema and where is the table stored?
- Optimization: Can we improve the query execution?
- Plan generation: What operations need to be executed?

For example, your SQL:

```sql
SELECT SUM(amount)
FROM transactions;
```

must become a plan describing how to read the data and calculate the sum.

---

**4. Metastore**

(Metadata management)

The Metastore stores information about tables, not the actual customer records.

It can provide:

- Database names.
- Table names.
- Column names and data types.
- Storage locations.
- File formats.
- Partition information.

For example, when Hive needs the `transactions` table, the Metastore can tell it:

```text
Database: sales
Table: transactions
Columns: customer_id, amount
Format: ORC
Location: /warehouse/sales/transactions
```

The Compiler uses this information to understand the table.

---

**5. Execution Engine**

(Query execution)

The Execution Engine takes the execution plan and coordinates its execution.

In the architecture shown, Hive uses Hadoop MapReduce as its execution backend.

It communicates with Hadoop to get the actual work performed.

Important distinction:

The Compiler creates the plan. The Execution Engine coordinates its execution.

### B. Hadoop components

Now let's understand the Hadoop side.

**6. Resource Manager**

(Resource allocation)

The ResourceManager belongs to YARN.

It manages cluster resources such as:

- CPU.
- Memory.
- Available computing capacity.

When Hive needs to execute a distributed job, the execution system requests resources from Hadoop.

The ResourceManager coordinates their allocation.

---

**7. Task Trackers**

(Distributed execution workers)

The diagram shows TaskTrackers as the workers that execute MapReduce tasks.

They receive work and execute it using the available cluster resources.

For example, if you have 100 million transaction records distributed across several machines, the work can be divided into smaller tasks and processed in parallel.

---

**8. NameNode**

(HDFS metadata management)

The NameNode is the master service of HDFS.

It knows:

- Which files exist.
- Which directories exist.
- Which blocks make up each file.
- Which DataNodes hold those blocks.

It manages filesystem metadata.

It does not normally store the actual file contents.

---

**9. DataNodes**

(Physical data storage)

DataNodes store the actual HDFS data blocks.

For example, a large file might be divided into blocks and distributed across several DataNodes.

The NameNode tracks their locations.

When a job needs to read a file, the processing framework obtains the necessary information and reads the blocks from the DataNodes.

**A distinction worth remembering:**

- Hive Metastore manages metadata about tables.
- HDFS NameNode manages metadata about files and blocks.

They are two different metadata systems serving two different purposes.

## 3. Follow the eight steps: What happens when you execute SQL?

Let's use the same example throughout:

```sql
SELECT
    customer_id,
    SUM(amount)
FROM transactions
GROUP BY customer_id;
```

Imagine `transactions` contains 100 million records distributed across HDFS.

### Step 1 — Execute query

(Diagram: Arrow 1)

UI → Driver

You submit the SQL statement through the user interface.

For example, in Beeline:

```sql
SELECT customer_id, SUM(amount)
FROM transactions
GROUP BY customer_id;
```

What happens?

1. Beeline sends the SQL statement to HiveServer2.
2. HiveServer2 manages the session and passes the request into Hive's Driver.
3. The Driver starts the query lifecycle.

**Why do we need the Driver?**

Because Hive needs something to coordinate the entire process. We don't want the user interface responsible for compiling, executing and managing distributed jobs.

### Step 2 — Get plan

(Diagram: Arrow 2)

Driver → Compiler

The Driver asks the Compiler to understand the query and generate an execution plan.

The Compiler now needs to answer questions such as:

- Does the `transactions` table exist?
- Does `customer_id` exist?
- Is `amount` numeric?
- Where is the table stored?
- How should the aggregation be performed?

The Compiler cannot answer all these questions using SQL syntax alone.

It needs metadata.

That's why the next step involves the Metastore.

### Step 3 — Get metadata

(Diagram: Arrow 3)

Compiler → Metastore

The Compiler requests information about the `transactions` table.

For example:

```text
Database: sales

Table: transactions

Columns:
    transaction_id BIGINT
    customer_id BIGINT
    amount DOUBLE

Format: ORC

Location:
    /warehouse/sales/transactions
```

The Metastore looks up the table definition and returns the relevant information.

**Notice:** The Metastore doesn't scan the 100 million transaction records.

It provides information about where the data is and how it is structured.

### Step 4 — Send metadata

(Diagram: Arrow 4)

Metastore → Compiler

The Metastore returns the requested metadata.

Now the Compiler knows:

- The table exists.
- The required columns exist.
- Their data types.
- The physical storage location.
- The storage format.

The Compiler can use this information to construct a valid execution plan.

This is also where semantic validation matters.

For example, if you wrote:

```sql
SELECT unknown_column
FROM transactions;
```

The Compiler can reject the query because that column isn't present in the table schema.

### Step 5 — Send plan

(Diagram: Arrow 5)

Compiler → Driver

Now the Compiler produces an execution plan and sends it back to the Driver.

But what exactly is an execution plan?

It's a description of the operations needed to answer your SQL query.

For our example:

```sql
SELECT customer_id, SUM(amount)
FROM transactions
GROUP BY customer_id;
```

The logical operations are approximately:

**Read transactions**

**Group records by customer_id**

**Calculate SUM(amount)**

**Produce final results**

The actual physical plan can contain multiple stages, including map operations, shuffles and reduce operations.

This is where query optimization becomes important.

For example, Hive might eliminate unnecessary partitions or push filters closer to the data scan.

### Step 6 — Execute plan

(Diagram: Arrow 6)

Driver → Execution Engine

The Driver sends the execution plan to the Execution Engine.

Now Hive moves from understanding the query to actually executing it.

This is where Hadoop becomes involved.

The diagram breaks Step 6 into four substeps.

#### Step 6a — Execute job

(Diagram: Arrow 6a)

Execution Engine → ResourceManager

The execution system submits the required distributed work to Hadoop.

The ResourceManager coordinates resource allocation.

For example, imagine our cluster has three worker nodes:

| Worker | Available memory |
|--------|--------|
| Worker 1 | 8 GB |
| Worker 2 | 8 GB |
| Worker 3 | 8 GB |

The cluster has 24 GB of worker memory in total, although not all of it is available to applications.

YARN allocates resources according to its scheduling policies and current workload.

The purpose is to allow multiple jobs to share the cluster without arbitrarily consuming all its resources.

#### Step 6b — Job done / execution coordination

(Diagram: Arrow 6b)

ResourceManager / Hadoop execution framework → Execution Engine

The diagram represents the completion notification returning to Hive's Execution Engine.

In reality, execution is more involved than a single message.

The job can contain multiple tasks:

- Some tasks read data.
- Some tasks perform partial aggregations.
- Some tasks shuffle intermediate data.
- Other tasks perform final aggregation.

The execution framework tracks the tasks and their status.

If a task fails, Hadoop may retry it depending on the failure and configuration.

The Execution Engine coordinates the query's progress and completion.

#### Step 6c — Metadata operations (DDLs)

(Diagram: Arrow 6c)

Execution Engine ↔ Metastore

This arrow represents metadata operations, particularly DDL operations.

DDL means Data Definition Language.

Examples:

```sql
CREATE TABLE customers (...);
```

```sql
ALTER TABLE customers ADD COLUMNS (...);
```

```sql
DROP TABLE customers;
```

These operations can change table definitions in the Metastore.

For example, when you create a table, Hive registers information such as:

- Database and table name.
- Columns and data types.
- Storage location.
- File format.
- Table properties.

The exact operations depend on the SQL statement. Not every SELECT query modifies the Metastore.

#### Step 6d — DFS operations

(Diagram: Arrow 6d)

Execution Engine → NameNode

DFS stands for Distributed File System.

Here, the execution system interacts with HDFS.

For example, when reading the transactions table:

1. It needs to access the table's storage location.
2. HDFS metadata is consulted to locate the file blocks.
3. The NameNode provides block-location information.
4. Workers read the actual data blocks from the appropriate DataNodes.
5. The records are processed.

An important distinction:

**The NameNode manages filesystem metadata; DataNodes supply the actual data.**

The diagram simplifies this interaction by drawing the connection to the NameNode, but the actual data transfer happens between clients/workers and DataNodes.

### Step 7 — Send results

(Diagram: Arrow 7)

Execution Engine → Driver

Once the execution finishes, the Execution Engine makes the query results available to the Driver.

For example:

| customer_id | sum(amount) |
|--------|--------|
| 101 | 4500 |
| 102 | 3200 |
| 103 | 8900 |

The Driver now manages returning the results to the client.

### Step 8 — Fetch results

(Diagram: Arrow 8)

Driver → UI (client fetches results)

Finally, the user receives the results through the client interface.

In Beeline, you see the result rows printed in your terminal.

The query lifecycle is now complete.

---

## 4. Put the entire process together

Here's the complete sequence in a simplified form:

### Hive query lifecycle

1. **User submits SQL**
   
   UI sends the query to Driver.
2. **Driver requests compilation**
   
   Compiler analyzes the SQL.
3. **Compiler requests metadata**
   
   Metastore provides table definitions.
4. **Compiler builds execution plan**
   
   Driver receives the plan.
5. **Driver starts execution**
   
   Execution Engine coordinates the work.
6. **Hadoop executes distributed jobs**
   
   YARN allocates resources; workers process the data.
7. **HDFS supplies data**
   
   NameNode provides block metadata; DataNodes serve data blocks.
8. **Results return to the user**
   
   Execution Engine → Driver → UI.

## 5. How does the data actually move through Hadoop?

Let's go one level deeper because this is where Data Engineering becomes interesting.

Suppose we have a 10 GB transactions file stored in HDFS.

For illustration, assume it is split into five 2 GB blocks.

Illustrative distribution, ignoring replication. Each block in this example is 2 GB.

```text
HDFS transactions file (10 GB)
  ├─ Blocks 1 and 2 → Worker 1 → partial sums by customer_id
  ├─ Blocks 3 and 4 → Worker 2 → partial sums by customer_id
  └─ Block 5        → Worker 3 → partial sums by customer_id

Partial sums from all workers
  → Shuffle by customer_id
  → Reduce: combine partial sums for each customer
  → Final customer totals
```

Why is this powerful?

Instead of one machine reading and processing all 10 GB, Hadoop can distribute the work across multiple workers.

However, the benefit depends on the workload, data distribution, network, available resources and shuffle overhead.

For our `GROUP BY customer_id` query:

1. Workers read their assigned data.
2. Each worker calculates partial totals for customers.
3. Intermediate results are shuffled so records for the same customer reach the same aggregation task.
4. Final totals are calculated.
5. Results are returned.

This is the basic idea behind distributed aggregation.

---

## 6. Important: this diagram uses an older Hadoop architecture

I want to point this out because you will encounter different Hadoop architecture diagrams throughout your course.

Your diagram contains:

- ResourceManager.
- TaskTrackers.

These names belong to different generations of Hadoop architecture.

| Hadoop generation | Resource manager | Worker service |
|--------|--------|--------|
| Hadoop 1 / MRv1 | JobTracker | TaskTracker |
| Hadoop 2+ / YARN | ResourceManager | NodeManager |

The diagram mixes the YARN ResourceManager terminology with the older TaskTracker terminology.

In a modern YARN-based architecture:

- ResourceManager manages cluster resources.
- NodeManagers run on worker nodes.
- An ApplicationMaster coordinates an individual application.
- MapReduce tasks run in containers allocated through YARN.

So don't memorize TaskTracker as the modern YARN worker service.

Also, Hive doesn't have to use MapReduce. It can use execution engines such as Tez, and modern deployments can use Spark or other supported architectures.

The fundamental Hive concepts remain the same: Driver, Compiler, Metastore and Execution Engine.

## 7. Connect this diagram to our own setup

Now let's relate everything to what we've installed.

Remember our command:

```powershell
docker exec -it hive4 hdfs getconf -confKey fs.defaultFS
```

It returned:

```text
file:///
```

This means our current Hive environment is configured to use the local filesystem rather than HDFS.

Here's how the architecture compares:

| Diagram component | Our current setup |
|--------|--------|
| UI | Beeline |
| Driver | Hive query management |
| Compiler | Hive query compilation |
| Metastore | Present in Hive architecture, deployment details not yet verified |
| Execution Engine | Configured engine not yet verified |
| ResourceManager | Not established |
| TaskTrackers / NodeManagers | Not established |
| NameNode | Not established |
| DataNodes | Not established |
| Filesystem | Local filesystem (`file:///`) |

So we can study Hive's query lifecycle with our existing installation, but we cannot reproduce the entire distributed Hadoop execution shown in this diagram yet.

That is exactly why your interest in using Google Cloud Dataproc is relevant.

---

## 8. Test your understanding

I want you to teach these concepts back to me. Don't worry about getting everything right; I'll correct your reasoning.

### Hive architecture quiz

*The saved conversation preserves the six-question quiz heading. The questions and explained answers below were reconstructed from the lesson.*

1. **You submit a query in Beeline. Which component manages it until you fetch the results?**  
   **Answer:** The Driver. Beeline sends the SQL through HiveServer2. The Driver requests a plan from the Compiler, passes the plan to the Execution Engine, and makes the results available to the client.

2. **Where can Hive detect an unknown column before it reads any transaction rows?**  
   **Answer:** In the Compiler, during semantic analysis. It compares the column in the query with the schema returned by the Metastore. A query can have valid SQL syntax and still reference a column the table does not contain.

3. **For a table stored in HDFS, who knows the table location, who knows the block locations, and who supplies the bytes?**  
   **Answer:** The Hive Metastore records the table’s storage location and format. The HDFS NameNode tracks which blocks make up each file and which DataNodes hold them. Workers read the bytes from those DataNodes.

4. **Why does the distributed customer-total example need a shuffle after each worker calculates partial sums?**  
   **Answer:** One customer’s transactions can occur in blocks read by different workers. Shuffling by `customer_id` brings that customer’s partial sums to the same aggregation task so it can calculate one final total.

5. **A diagram pairs a ResourceManager with TaskTrackers. Which two Hadoop generations does it combine?**  
   **Answer:** Hadoop 1 MapReduce used a JobTracker and TaskTrackers. YARN uses a ResourceManager and worker-side NodeManagers. An ApplicationMaster coordinates each application, and MapReduce tasks run in allocated containers.

6. **The command inside `hive4` returned `file:///`. What does that establish about the Docker setup?**  
   **Answer:** The configured default filesystem is local to the container. The command reads a filesystem setting. The execution engine, Metastore deployment details, and presence of HDFS or YARN services require separate evidence.

**One final takeaway:** Hive is the SQL and warehouse layer, the Metastore describes the tables, Hadoop provides distributed storage and resource management, and the execution engine turns the query plan into actual work.

When you understand how those responsibilities interact, you're no longer just learning Hive syntax. You're understanding how a distributed data platform operates.

