# Apache Hive

## What is Apache Hive?

Apache Hive is a distributed data warehouse system built in the Hadoop ecosystem. It lets you use **HiveQL**, Hive’s SQL dialect, to read, write, and analyze large datasets in distributed storage. For example, a shop can keep a year of orders in daily files and use Hive to calculate how much each customer spent. [Apache Hive overview]

### Why was Hive created?

In early Hadoop, answering that sales question often meant writing a Java MapReduce job. An engineer had to specify how to extract each customer ID, bring that customer's orders together, and add the amounts. Hive lets the engineer express the calculation with `GROUP BY customer_id` and `SUM(amount)`. Hive then plans how the cluster will carry it out.

### How does Hive compare with MySQL or PostgreSQL?

All three systems support SQL. The practical difference is the work you need them to do. A checkout service might use MySQL or PostgreSQL to find one order by its indexed ID and update its payment status while the customer waits. A sales analyst might use Hive to scan millions of orders and summarize revenue by month. Distributing a large scan across workers helps the analyst, while starting and coordinating those tasks adds overhead to a small lookup.

## Where do the table and its data live?

Consider a table called `sales.orders`. Three parts work together when you query it.

| Part | What it does for this table |
| --- | --- |
| Storage | Holds the order records, for example in Parquet files grouped by date. |
| Hive Metastore | Records the table name, column types, file format, and locations of registered partitions. |
| Hive query engine | Looks up the table definition, plans the query, and coordinates the work needed to return a result. |

This division explains how Hive can register existing files as an **external table** without copying the orders. It also supports **managed tables**, where Hive manages the lifecycle of the underlying data as well as the table definition. [Hive table definitions]

### Which storage systems can Hive use?

File-backed tables can use HDFS or cloud storage such as Amazon S3, Azure Data Lake Storage, and Google Cloud Storage when the deployment has the required connectors and permissions. Kafka works differently. Hive's Kafka storage handler maps a table to a **topic** and reads its records as messages. [Hive overview] · [Hive Kafka storage handler]

## What happens when you run a query?

Suppose you request customer totals for December 1. Hive checks the column names and types against the Metastore and builds an execution plan. If the table is partitioned by date, the plan can skip other days. For a distributed aggregation, an execution engine such as Apache Tez can run tasks that read the selected files and combine the amounts by customer. Older Hive deployments also used MapReduce. Query time depends on the data scanned, the work required, and available resources. [Hive query plans]

## Can Hive update a single row?

Yes. A **full ACID transactional ORC table** supports row-level `UPDATE` and `DELETE`. For example, when a payment amount is corrected, Hive can record the change in delta files. Readers combine the relevant files to see a consistent version of the order. Later, **compaction** consolidates files to reduce the work future readers must do. This lets a correction take effect without immediately rewriting the whole partition. [Hive transactions and compaction]

## HiveQL practice with the customers table

```sql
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
```

> **Check before running.** Verify the `use database` syntax, the closing parenthesis after `STORED AS TEXTFILE`, and the statement terminators. Also check whether the quoted value `'true'` is accepted for the `BOOLEAN` column in this setup.

## Worked example — daily orders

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

## Loading a file into a Hive table

In my lab, I checked the default warehouse directory with `set hive.metastore.warehouse.dir;`. Hive returned `hive.metastore.warehouse.dir=/opt/hive/data/warehouse`. To use a different location for a table, specify its path when creating the table.

Once the table exists, we can load the file. For a file in HDFS, the command starts with `load data inpath 'HDFS file location'`. For a local file, my notes use this example:

```sql
load data local inpath"C:\Users\ofawaz94\Desktop\table1.txt" into table TABLENAME; 

SELECT * FROM TABLENAME;
```

> **Check the local path.** The example uses a Windows desktop path. In my Docker lab, Hive needed a path it could read inside the container. Check the spacing and quoting around `inpath` before running this example.

### What went wrong in my Docker lab?

Hive couldn’t find `table1.txt` inside the container, and the `d2` database had no table to load it into. I also mixed up the two prompts. I entered PowerShell commands in Beeline and Hive SQL in PowerShell.

1. In **PowerShell**, I copied the file into the container.
2. In **Beeline**, I created `d2.table1` and loaded the file.
3. I ran `SELECT * FROM d2.table1;` and saw all six rows.

## What happens when you drop a table?

When you drop an internal (managed) table in Hive, Hive removes the table’s metadata from the metastore and deletes the underlying data from storage.

When you drop an external table, Hive removes the table’s metadata but, by default, leaves the data files in their original location, such as HDFS. You can query those files again by creating an external table that points to the same location.