**MapReduce** is a software framework for processing large data sets in a distributed fashion over a several machines. The core idea behind MapReduce is mapping your data set into a collection of (key, value) pairs, and then reducing over all pairs with the same key.

The overall concept is simple, but is actually quite expressive when you consider that:

Almost all data can be mapped into (key, value) pairs somehow, and
Keys and values may be of any type: strings, integers, dummy types, and, of course, (key, value) pairs themselves

The canonical MapReduce use case is counting word frequencies in a large text, but some other examples of what you can do in the MapReduce framework include:

Distributed sort
Distributed search
Web‐link graph traversal
Machine learning

**1. What is the order of the three steps to Map Reduce?**

Map -> Shuffle and Sort -> Reduce

**2. What is a benefit of using pre-built Hadoop images?**

Quick prototyping, deploying, and guaranteed bug free.

**3. What is the difference between low level interfaces and high level interfaces?**

Low level deals with storage and scheduling while high level deals with interactivity.

**4. What is the purpose of YARN?**

Allows various applications to run on the same Hadoop cluster.

If you want to read more:
https://nyu-cds.github.io/python-bigdata/02-mapreduce/