# Apache Hive

## What is Apache Hive?

Apache Hive is a distributed data warehouse system built in the Hadoop ecosystem. It lets you use SQL, called **HiveQL**, to read, write, and analyze large datasets in distributed storage. For example, a shop can keep a year of orders in daily files and use Hive to calculate how much each customer spent. [Apache Hive overview]

### Why was Hive created?

In early Hadoop, answering that sales question often meant writing a Java MapReduce job. An engineer had to specify how to extract each customer ID, bring that customer's orders together, and add the amounts. Hive lets the engineer express the calculation with `GROUP BY customer_id` and `SUM(amount)`. Hive then plans how the cluster will carry it out.

### How does Hive compare with MySQL or PostgreSQL?

All three systems support SQL. The practical difference is the work you need them to do. A checkout service might use MySQL or PostgreSQL to find one order by its indexed ID and update its payment status while the customer waits. A sales analyst might use Hive to scan millions of orders and summarize revenue by month. Distributing a large scan across workers helps the analyst, while starting and coordinating those tasks adds overhead to a small lookup.

## Where do the table and its data live?

Consider a table called `sales.orders`. Three parts cooperate to answer a query against it.

| Part | What it does for this table |
| --- | --- |
| Storage | Holds the order records, for example in Parquet files grouped by date. |
| Hive Metastore | Records the table name, column types, file format, and locations of registered partitions. |
| Hive query engine | Looks up the table definition, plans the query, and coordinates the work needed to return a result. |

This division explains how Hive can register existing files as an **external table** without copying the orders. It also supports **managed tables**, where Hive manages the lifecycle of the underlying data as well as the table definition. [Hive table definitions]
### Which storage systems can Hive use?

File-backed tables can use HDFS or cloud storage such as Amazon S3, Azure Data Lake Storage, and Google Cloud Storage when the deployment has the required connectors and permissions. Kafka works differently. Hive's Kafka storage handler maps a table to a **topic** and reads its records as messages. [Hive overview]· [Hive Kafka storage handler]
## What happens when you run a query?

Suppose you request customer totals for December 1. Hive checks the column names and types against the Metastore and builds an execution plan. If the table is partitioned by date, the plan can skip other days. For a distributed aggregation, an execution engine such as Apache Tez can run tasks that read the selected files and combine the amounts by customer. Older Hive deployments also used MapReduce. Query time depends on the data scanned, the work required, and available resources. [Hive query plans]

## Can Hive update a single row?

Yes. A **full ACID transactional ORC table** supports row-level `UPDATE` and `DELETE`. For example, when a payment amount is corrected, Hive can record the change in delta files. Readers combine the relevant files to see a consistent version of the order. Later, **compaction** consolidates files to reduce the work future readers must do. This lets a correction take effect without immediately rewriting the whole partition. [Hive transactions and compaction]

some code for hive, 

Show databases; 

use database <db-name>

create table customers (
customer_id INT,
name STRING,
city STRING,
state STRING,
registration_date STRING,
is_active BOOLEAN)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ','
STORED AS TEXTFILE
)
 INSERT INTO customers VALUES(1,'Omar','El-Sherouk', 'New Cairo', '2020-01-22',
'true');

select * from customers;

## Worked example: daily orders

### Follow the query

> **How much did customer 42 spend on December 1?** Suppose a shop stores a year of orders in Parquet files, with a registered Hive partition for each date.

```text
Beeline sends the SQL to HiveServer2
             |
             v
Hive plans the query <---- Metastore supplies the schema and partition locations
             |
             v
Workers read customer_id and amount from the December 1 Parquet files
             |
             v
Group by customer_id and sum the amounts ----> Customer 42: 49.50
```