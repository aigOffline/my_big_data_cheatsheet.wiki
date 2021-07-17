A Spark program typically follows a simple paradigm:

A driver is the main program.
One or more workers, called executors, run code sent to them by the driver on their partitions of the RDD which is distributed across the cluster.
Results are then sent back to the driver for aggregation or compilation.
Remember that an RDD is a Resilient Distributed Data set, which is essentially a distributed collection of items.

Essentially the driver program creates one or more RDDs, applies operations to transform the RDD, then invokes some action on the transformed RDD.

Spark Execution
Spark applications are run as independent sets of processes, coordinated by a SparkContext in the driver program. The context will connect to some cluster manager (e.g. YARN) which allocates system resources.

Each worker in the cluster is managed by an executor, which is in turn managed by the SparkContext. The executor manages computation as well as storage and caching on each machine.

**Which part of SPARK is in charge of creating RDDs?**

Driver Program

**What is Yarn?**

Ans. Yarn is one of the key features in Spark, providing a central and resource management platform to deliver scalable operations across the cluster.

**What are Actions in Spark?**

Ans. An action helps in bringing back the data from RDD to the local machine. An action’s execution is the result of all previously created transformations.

**What file systems does Spark support?**

Ans. Hadoop distributed file system (HDFS), local file system, and Amazon S3.

**What do you understand by SchemaRDD?**

Ans. SchemaRDD is an RDD that consists of row objects (wrappers around the basic string or integer arrays) with schema information about the type of data in each column.

**What is Apache Spark?**

Spark is a fast, easy-to-use and flexible data processing framework. It has an advanced execution engine supporting cyclic data flow and in-memory computing. Spark can run on Hadoop, standalone or in the cloud and is capable of accessing diverse data sources including HDFS, HBase, Cassandra and others.

These are some of the popular questions asked in an Apache Spark interview. Always be prepared to answer all types of questions — technical skills, interpersonal, leadership or methodology. If you are someone who has recently started your career in big data, you can always get certified in Apache Spark to get the techniques and skills required to be an expert in the field.

**Why should you define your own schema?**
Ans: Benefits of user defined schemas include:

Avoiding the extra scan of your data needed to infer the schema
Providing alternative data types
Parsing only the fields you need