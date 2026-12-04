# Hive Architecture

This diagram explains how **different applications connect to Hive, how Hive processes SQL queries, where it gets table information, and how it uses Hadoop to execute queries and store data.**

Let's understand it from the top down, then follow one SQL query through the entire architecture.

The most important idea is that Hive is not one single program doing everything. It is a collection of components, each with a specific responsibility.

## 1. The big picture: four layers

| Layer | Role in a query |
|---|---|
| 1. Hive clients | Applications submit SQL and fetch results. |
| 2. Hive services | Hive accepts SQL, retrieves metadata and plans and coordinates the work. |
| 3. Processing system | MapReduce or Tez runs distributed tasks. YARN allocates resources for YARN-based engines. |
| 4. HDFS | DataNodes store the blocks that make up the table files. |

```mermaid
flowchart TD
  C["Thrift client / JDBC / ODBC"] --> HS["HiveServer2"]
  HS --> D["Hive Driver"]
  D --> P["Compiler and Optimizer"]
  P <-->|table definitions| M["Metastore"]
  M --> DB["Derby or MySQL"]
  P --> E["Executor"]
  E --> W["MapReduce or Tez tasks"]
  Y["YARN, for MRv2 or Tez"] -->|allocates resources| W
  W <-->|read or write files| H["HDFS"]
```

Think of the architecture as a company:

- Clients are the people requesting a service.
- Hive Services are the office receiving and organizing requests.
- The Processing System is the workforce doing the actual work.
- HDFS is the storage facility containing the data.

Now let's understand each layer.

## 2. Layer 1 — Hive Clients

Look at the top of your diagram.

You have three types of applications:

- Thrift Application
- JDBC Application
- ODBC Application

Why do we need three different types?

Because applications are written using different technologies and need different ways to communicate with Hive.

### A. Thrift Application → Hive Thrift Client

First, what is Apache Thrift?

Apache Thrift is a framework that allows applications written in different programming languages to communicate with each other.

For example:

- A Python application can communicate with a Java service.
- A Java application can communicate with another service written in a different language.

The Hive Thrift Client provides the client-side communication interface.

Think of Thrift as a communication mechanism between different software systems.

### B. JDBC Application → Hive JDBC Driver

JDBC stands for Java Database Connectivity.

It allows Java applications to connect to databases and query engines.

For example, a Java application might execute:

```sql
SELECT employee_id, employee_name FROM employees;
```

The Hive JDBC Driver implements the JDBC interface and communicates with HiveServer2.

**This is exactly what happens in our Beeline setup.**

From the shell where Beeline is installed:

```powershell
beeline -u "jdbc:hive2://localhost:10000/default"
```

Beeline uses Hive's JDBC driver to communicate with HiveServer2.

### C. ODBC Application → Hive ODBC Driver

ODBC stands for Open Database Connectivity.

It provides a standardized way for applications to communicate with databases through ODBC drivers.

For example:

- Power BI.
- Reporting tools.
- Other analytical applications.

A Power BI user could connect to Hive through an appropriate Hive ODBC driver and retrieve data for reporting.

### Why are these three options important?

Because Hive isn't designed to be accessed only by one application.

Different applications can communicate with the same Hive service using different client interfaces.

| Client | Typical use |
|--------|--------|
| Thrift | Cross-language service communication |
| JDBC | Java applications and Beeline |
| ODBC | BI and reporting applications |

All three paths lead to the same central component.

That component is HiveServer2.

---

## 3. Layer 2 — Hive Services

This is where the actual Hive query management happens.

There are several components here, and they have different responsibilities.

### A. Hive Server (HiveServer2)

HiveServer2 is the service that allows external applications to connect to Hive.

Its responsibilities include:

1. Accepting client connections.
2. Creating sessions.
3. Authenticating users when configured.
4. Receiving SQL statements.
5. Passing queries into Hive's query-processing components.
6. Returning query results to clients.

Think of it as the reception desk of Hive.

For example, when you execute:

```sql
SHOW DATABASES;
```

Beeline sends the SQL statement to HiveServer2.

HiveServer2 then manages the request.

**Important:** HiveServer2 does not itself perform all the SQL compilation and data processing. It delegates that work to the Hive query-processing machinery.

And remember our Docker setup?

Your HiveServer2 is listening on port `10000`.

That's why we connect using:

```text
localhost:10000
```

### B. Hive Driver

Inside Hive Services, the diagram shows the Hive Driver.

This is a very important component.

The Driver manages the lifecycle of a Hive query.

Its responsibilities include:

- Managing the query execution lifecycle.
- Coordinating compilation.
- Managing the execution plan.
- Coordinating the execution engine.
- Tracking query status.
- Making results available to the client.

Think of the Driver as the project manager of a query.

It doesn't necessarily perform every computation itself. It coordinates the components that do.

### Important distinction: Two different things called Driver

There is a naming trap in this diagram.

| Component | Where it exists | Purpose |
|--------|--------|--------|
| Hive JDBC Driver | Client side | Connects Java applications to HiveServer2 |
| Hive Driver | Hive server side | Manages query compilation and execution |

They are not the same thing!

### C. Compiler

The Compiler is responsible for understanding your SQL statement and turning it into an execution plan.

Imagine you execute:

```sql
SELECT department, AVG(salary)
FROM employees
GROUP BY department;
```

The Compiler needs to understand:

1. Is the SQL syntax valid?
2. Does the `employees` table exist?
3. Does the `department` column exist?
4. Is `salary` numeric?
5. Where is the table stored?
6. What operations are required to answer the query?

The Compiler performs several stages:

| Stage | Responsibility |
|--------|--------|
| Parsing | Checks SQL syntax and builds a representation of the query |
| Semantic analysis | Resolves tables, columns and data types. Authorization checks depend on configuration |
| Metadata retrieval | Gets table information from the Metastore |
| Plan generation | Builds a logical and physical execution plan |

For example, the SQL:

```sql
SELECT department, AVG(salary)
FROM employees
GROUP BY department;
```

can be represented conceptually as:

```text
Read employees → Group by department → Calculate average salary → Return results
```

The Compiler describes the work. The execution system performs it.

### D. Optimizer

The Optimizer improves the execution plan before the query runs.

Why do we need it?

Because two execution plans can produce the same result but have very different performance.

Imagine you have a table containing 500 million transactions, but you only need transactions from 2026.

```sql
SELECT transaction_year
FROM transactions
WHERE transaction_year = 2026;
```

A naive plan might scan every record.

An optimized plan might use partition pruning to read only the 2026 partition, assuming the table is partitioned appropriately.

**Without partition pruning**

Data scanned **500 million records**

---

**With partition pruning**

Data scanned (illustrative) **50 million records**

Illustrative example, assuming the selected partition contains 10% of the data.

Less unnecessary data scanning can mean:

- Less disk I/O.
- Less network traffic.
- Less processing.
- Faster query execution.
- Lower infrastructure cost.

Other optimization techniques include predicate pushdown, join reordering and choosing efficient execution strategies.

**The Optimizer tries to find a more efficient way to produce the same result.**

### E. Executor

The Executor is responsible for coordinating the execution of the physical plan.

It works with the selected execution backend.

For example, the physical plan might require:

1. Reading data from HDFS.
2. Filtering records.
3. Grouping records.
4. Performing aggregations.
5. Writing the final output.

The Executor coordinates the work through the execution engine and backend.

Don't confuse the Executor with YARN:

- Executor: part of Hive's query execution machinery.
- YARN: manages cluster resources.
- MapReduce or Tez: executes the distributed processing tasks.

The exact internal responsibilities and class boundaries vary between Hive versions. Your diagram is a conceptual representation.

---

## 4. The Metastore — where Hive gets table information

This is arguably one of the most important concepts in the entire Hive architecture.

Look at the blue Metastore box in your diagram.

The Metastore manages the metadata describing Hive databases, tables, partitions and storage.

Let's imagine you create this table:

```sql
CREATE TABLE employees (
    employee_id INT,
    employee_name STRING,
    department STRING,
    salary DOUBLE
)
STORED AS ORC;
```

Where does Hive remember that table definition?

In the Metastore.

The Metastore stores information such as:

| Metadata | Example |
|--------|--------|
| Database | company |
| Table | employees |
| Column 1 | employee_id INT |
| Column 2 | employee_name STRING |
| Column 3 | salary DOUBLE |
| Grouping column | department STRING |
| File format | ORC |
| Storage location | Warehouse directory |
| Partitions | Year, month, etc. |

But notice something:

**The Metastore does not normally store the actual employee records.**

It stores information describing the data.

### A. Derby / MySQL

Look at the cylinder connected to the Metastore.

It says:

```text
Derby / MySQL
```

These are relational database management systems that can store the Metastore's metadata persistently.

Why does the Metastore need another database?

Because it needs a reliable place to save and retrieve its metadata.

For example:

```text
Hive
  |
  v
Hive Metastore Service
  |
  v
Metastore database
  |
  v
MySQL / Derby
```

Let's distinguish the two:

| Component | Responsibility |
|--------|--------|
| Hive Metastore | Provides metadata management services |
| MySQL / Derby | Physically persists the Metastore records |

Derby is often used in embedded or development configurations.

MySQL or PostgreSQL are common choices for a standalone production Metastore database.

### B. Why do we need a Metastore at all?

Imagine you have 1,000 Hive tables.

Without a central metadata service, every query engine would need its own way of discovering:

- Table schemas.
- Storage locations.
- Partition information.
- File formats.

That would create duplication and inconsistency.

The Metastore provides a shared catalog that compatible query engines can use.

For example, Hive and Trino can both use the Hive Metastore to discover table definitions, even though they are different query engines.

That's an important architectural benefit.

---

## 5. Layer 3 — Processing System

Now we leave the Hive Services layer and move into Hadoop's processing infrastructure.

Your diagram shows:

- MapReduce 1
- MapReduce 2
- Tez
- YARN

These technologies are responsible for executing distributed workloads.

First, let's distinguish storage from processing.

| Component | Main responsibility |
|--------|--------|
| HDFS | Stores data |
| MapReduce | Processes data |
| Tez | Executes data-processing workflows |
| YARN | Manages cluster resources |

They cooperate, but they solve different problems.

### A. MapReduce

Apache Hadoop MapReduce is a distributed processing framework.

It divides a large processing job into smaller tasks that can run across multiple machines.

Let's use our employee example.

Suppose we have 100 million employee-related transaction records stored across HDFS.

We want:

```sql
SELECT department, SUM(salary)
FROM employees
GROUP BY department;
```

MapReduce can divide the work conceptually into two major phases:

**Map phase**

Workers read their assigned input records and produce intermediate key-value pairs.

For example:

```text
(Sales, 1000)
(IT, 2000)
(Sales, 1500)
(HR, 3000)
```

**Reduce phase**

During the shuffle, the framework routes values with the same key to the same reducer. The reducer adds the salaries for its department.

```text
(Sales, 2500)
(IT, 2000)
(HR, 3000)
```

This is the basic MapReduce programming model.

Hive can translate SQL operations into MapReduce jobs when MapReduce is selected as its execution engine.

### MapReduce 1 vs MapReduce 2

Your diagram shows both, so let's distinguish them.

| MapReduce 1 (MRv1) | MapReduce 2 (MRv2) |
|--------|--------|
| Older Hadoop architecture | Newer architecture |
| JobTracker | YARN ResourceManager + ApplicationMaster |
| TaskTracker | NodeManager |
| Resource management tightly coupled to MapReduce | Resource management separated into YARN |

This distinction is important because your diagram combines technologies from different Hadoop generations.

MapReduce 1 is not a YARN-based execution model in the same sense as MapReduce 2.

### B. YARN

Apache Hadoop YARN stands for:

**Yet Another Resource Negotiator.**

Its job is to manage resources across a Hadoop cluster.

Imagine you have five worker machines.

Each machine has:

- CPU capacity.
- Memory.
- Available resources.

Now imagine three different teams submit jobs simultaneously.

Without resource management, applications could compete unpredictably for resources.

YARN helps coordinate:

- Which applications get resources.
- How much memory they receive.
- Where application containers run.
- How cluster resources are shared.

YARN divides responsibility among three components. [Apache Hadoop YARN architecture](https://hadoop.apache.org/docs/stable/hadoop-yarn/hadoop-yarn-site/YARN.html)

Its main components include:

| Component | Responsibility |
|--------|--------|
| ResourceManager | Cluster-wide resource management and scheduling |
| NodeManager | Manages resources and containers on an individual worker |
| ApplicationMaster | Coordinates an individual application |

An important distinction:

**YARN doesn't store your data and doesn't calculate your SQL aggregation.**

It manages the resources that processing applications use.

### Why does the diagram show YARN underneath MapReduce 2 and Tez?

Because both can use YARN to obtain and manage cluster resources.

Think of YARN as the infrastructure manager, while MapReduce and Tez are different ways to perform the work.

### C. Tez

Apache Tez is another execution framework that can be used by Hive.

Why did Tez become important?

MapReduce typically uses a sequence of jobs with intermediate results written between stages, which can introduce disk I/O overhead.

Tez represents processing as a directed acyclic graph (DAG).

Instead of treating every operation as an isolated MapReduce job, Tez can organize multiple processing stages into a connected execution graph.

For example:

**Illustrative Tez execution DAG**

```text
Read transactions → Filter records ─┬→ Aggregate A ─┐
                                   └→ Aggregate B ─┴→ Combine results
```

The DAG can represent dependencies between stages and allow more efficient execution.

Hive can use a single Tez graph for work that would require several MapReduce jobs. [Apache Tez overview](https://tez.apache.org/)

### MapReduce vs Tez

| Criteria | MapReduce | Tez |
|--------|--------|--------|
| Execution model | Map and Reduce jobs | DAG |
| Intermediate processing | Often involves materialized intermediate data | Can optimize data flow between stages |
| Best suited to | Traditional batch processing | More flexible multi-stage processing |
| Hive usage | Available in deployments configured for MapReduce | Available in deployments configured for Tez |

Neither automatically replaces HDFS or YARN.

This is a crucial distinction:

- MapReduce and Tez are processing frameworks.
- YARN manages resources.
- HDFS stores data.

You can change the processing framework without necessarily changing the storage system.

---

## 6. Layer 4 — HDFS

Now we reach the bottom of the diagram.

**Hadoop Distributed File System (HDFS)**

**Its responsibility: distributed storage.**

It stores files across multiple machines in a Hadoop cluster.

Why do we need HDFS?

Imagine a company has 20 TB of data.

Storing and processing all that data on one ordinary machine might be impractical.

HDFS distributes the file data across multiple DataNodes.

For example:

```text
transactions.csv → 6 HDFS blocks
  DataNode 1 holds blocks 1 and 4
  DataNode 2 holds blocks 2 and 5
  DataNode 3 holds blocks 3 and 6
```

Illustrative block distribution without showing replication.

HDFS also provides replication to improve fault tolerance.

For example, with a replication factor of 3, each block has three copies distributed across appropriate DataNodes.

This helps protect against individual node or disk failures.

### How does Hive know where the data is?

Remember the Metastore?

Suppose you create:

```sql
CREATE TABLE employees (
    employee_id INT,
    employee_name STRING,
    department STRING,
    salary DOUBLE
)
STORED AS ORC;
```

The Metastore records information such as:

```text
Database: company
Table: employees
Format: ORC
Location: /warehouse/company/employees
```

The location points to the data in the underlying filesystem.

When Hive queries the table, the execution system uses the storage location and HDFS to access the files.

**Very important distinction:**

| Hive Metastore | HDFS NameNode |
|--------|--------|
| Knows about Hive tables | Knows about filesystem files |
| Knows column names and types | Knows file blocks and their locations |
| Stores table and partition metadata | Stores filesystem namespace metadata |
| Does not normally store the actual records | Coordinates access to the actual data blocks |

They are both metadata-management components, but they manage completely different things.

---

## 7. Now follow a complete SQL query through this architecture

Let's connect all four layers.

Suppose a data analyst wants to calculate total salary by department.

They execute:

```sql
SELECT
    department,
    SUM(salary) AS total_salary
FROM employees
GROUP BY department;
```

Here's what happens.

### End-to-end Hive query flow

1. **Client submits the SQL**
   
   A JDBC application, ODBC application or Thrift client sends the query through its respective client interface.
2. **HiveServer2 receives the request**
   
   It manages the client connection and session, then passes the query into Hive's query-processing machinery.
3. **Hive Driver coordinates compilation**
   
   The Compiler parses the SQL and checks its meaning.
4. **Compiler consults the Metastore**
   
   It obtains the `employees` schema, file format, partitions and storage location.
5. **Optimizer improves the plan**
   
   It looks for ways to reduce unnecessary work.
6. **Execution plan is generated**
   
   Hive's execution machinery prepares the work for the selected backend, such as MapReduce or Tez.
7. **YARN allocates resources**
   
   For a YARN-based backend, YARN allocates containers on the worker nodes.
8. **Workers read data from HDFS**
   
   The processing tasks access the necessary blocks from DataNodes.
9. **Distributed computation takes place**
   
   Workers calculate partial aggregations, exchange intermediate data when necessary, and calculate the final totals.
10. **Results return to the client**
    
    HiveServer2 makes the results available, and Beeline or another application displays them.

Notice how many technologies cooperate to answer one SQL query.

You write one SQL statement, but underneath it there may be dozens or hundreds of distributed operations.

## 8. Six caveats for reading the diagram

1. **Hive can use several storage systems.** HDFS is the filesystem shown in the course diagram. Hive can also read table files through other supported filesystem integrations and connectors.
2. **YARN allocates resources.** MapReduce or Tez tasks use the allocated CPU and memory to perform work such as a join or aggregation.
3. **The Metastore describes tables.** It maps a table or partition to a schema, format and location. HDFS manages the files and blocks at an HDFS location.
4. **Derby or MySQL persists the catalog.** In the diagram, the employee records live in table files in HDFS. The relational database holds the definitions that let Hive interpret those files.
5. **The diagram spans generations.** MRv1 uses JobTracker and TaskTracker. MRv2 uses YARN's ResourceManager, ApplicationMaster and NodeManager. Read MRv1, MRv2 and Tez as alternative execution paths.
6. **The original Hive CLI is a legacy interface.** Beeline is the usual command-line client for HiveServer2. The boxes represent responsibilities. Their boundaries need not correspond to individual processes or classes in Hive 4.2.1.

## 9. Mapping the diagram to the Docker lab

The lab runs **Windows 11 and Docker Desktop**, with **Hive 4.2.1** inside the Linux container named `hive4`. Beeline is available through the Spark installation. Using that copy of Beeline tells you how the client was installed. It does not identify the engine that runs a query on the server.

The earlier lab session checked the container's default filesystem from PowerShell.

```powershell
docker exec -it hive4 hdfs getconf -confKey fs.defaultFS
```

Reported output:

```text
file:///
```

Here, `file:///` selects the local filesystem visible to the process inside the Linux container. Even though the command starts with `hdfs`, it reads a configuration value. A table with an explicitly qualified location can use a different filesystem.

| Diagram component | Evidence from the lab |
|---|---|
| JDBC client and Hive JDBC Driver | Beeline uses the driver to connect to `jdbc:hive2://localhost:10000/default`. |
| HiveServer2 | The lab connected to the running service on port `10000`. |
| Hive Driver | Coordinates query processing inside Hive. |
| Compiler | The Beeline session reported compilation and semantic analysis for `SHOW TABLES`. |
| Optimizer and Executor | Part of Hive query processing. The work they perform depends on the statement. |
| Metastore | Catalog queries worked. The service deployment and configuration still need inspection. |
| Derby / MySQL | The backing database was not verified. |
| YARN | An active resource manager was not established. |
| MapReduce / Tez | The lab output did not establish either as the active execution backend. |
| HDFS | A running distributed HDFS cluster was not established. |
| Local filesystem | The default filesystem reported inside the container was `file:///`. |

For example, `SHOW TABLES IN d2;` completed as a DDL task and returned no rows. At the time of the check, the database existed and had no tables. HiveServer2 could answer this catalog question without workers scanning employee files.

This setup lets you practice Hive SQL, inspect schemas and follow query compilation on your laptop. A Google Cloud Dataproc cluster configured with the relevant services would let you follow the distributed parts of the course diagram, including resource allocation and work across nodes.

## 10. Responsibility summary

| Component | Question it answers | Responsibility |
|---|---|---|
| HiveServer2 | How do applications connect? | Accepts connections, manages sessions and exposes results. |
| Hive Driver | Who coordinates this query? | Tracks its lifecycle from compilation through execution and result retrieval. |
| Compiler | What does the SQL mean? | Resolves names and types against metadata and builds a plan. |
| Optimizer | How could Hive do less work? | Improves the plan while preserving the query's meaning. |
| Executor | Who starts the planned stages? | Coordinates physical tasks using the selected backend where needed. |
| Metastore | What does this table contain and where should Hive look? | Supplies the schema, file format, partitions and storage location. |
| Derby / MySQL | Where does the catalog persist? | Stores the Metastore's metadata records. |
| MapReduce / Tez | Who performs distributed computation? | Runs tasks that read, filter, exchange and aggregate records. |
| YARN | How are cluster resources shared? | Allocates resources to applications and manages containers. |
| HDFS | Where are the distributed files? | Tracks files and block locations through the NameNode and stores blocks on DataNodes. |

**The architecture in one sentence.** Applications submit SQL to HiveServer2, Hive plans the query using Metastore metadata, and, when distributed work is needed, the selected engine executes tasks that access table files in the configured storage system.

## 11. Six-question practice quiz

These practice questions and the final exercise were written for this guide.

| # | Question | Answer and explanation |
|---|---|---|
| 1 | Beeline sends an aggregation to HiveServer2. Which of the two drivers is involved on each side? | The JDBC driver sends the statement from Beeline. The server-side Hive Driver coordinates compilation and execution. |
| 2 | A query names a column missing from the table. Where can Hive discover the error before reading any rows? | During semantic analysis, the Compiler resolves the column against the schema from the Metastore. The query can have valid SQL syntax and still fail this check. |
| 3 | A table is partitioned by year. How can a filter on the partition key reduce the work? | Partition pruning can restrict the scan to the matching year directories. Less input reaches the workers, while the set of qualifying rows stays the same. |
| 4 | Which component knows that a table uses ORC, and which knows which DataNode holds a file block? | The Metastore supplies the table format. For HDFS files, the NameNode tracks block locations and DataNodes supply the bytes. |
| 5 | A Tez aggregation is waiting for memory on a shared Hadoop cluster. Who allocates the resources, and who calculates the totals? | YARN handles cluster resource allocation. Once resources are available, Tez tasks execute the aggregation operators in Hive's plan. |
| 6 | Does a successful Beeline session and a default filesystem of `file:///` establish that a distributed query ran? | No. The session demonstrates connectivity and the setting identifies a local default filesystem. A query plan and execution logs would provide evidence about a particular query's backend and tasks. |

## Final reasoning question

An analyst runs the same salary query twice. On the laptop, Hive can describe the table but reports a missing file when the query reads it. On the cluster, Hive reads the table but the aggregation waits for a YARN container. **Which parts of the architecture have already done their jobs in each case, and what would you inspect next?**

To check your reasoning, trace the two paths separately. For the laptop, a successful description shows the catalog entry is available. Follow its recorded location and check whether the file is visible to Hive inside the container. For the cluster, the reported wait points to resource allocation. Inspect the application's container request and queue capacity. Changing column definitions would address neither symptom.
