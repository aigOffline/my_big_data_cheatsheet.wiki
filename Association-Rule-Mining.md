**What Association Rule Mining Aims to Achieve?**

**Association Rule Mining is a Data Mining technique that finds patterns in data**

Association Rule Mining is one of the ways to find patterns in data. It finds:
* features (dimensions) that occur together
* features (dimensions) that are “correlated”

Step 1: Find all frequent itemsets.

![](file:///Users/aigerimmadakimova/Desktop/1_C9CFX0aeaYkzR59B5eNaLQ.png)
Step 2: Generate strong association rules from the frequent itemsets.

The Apriori algorithm is considered one of the most basic Association Rule Mining algorithms. It works on the principle that “ Having prior knowledge of frequent itemsets can generate strong association rules. ” The word Apriori means prior knowledge.
Apriori finds the frequent itemsets by a process called candidate itemset generation. This is an iterative approach, where k-itemsets are used to explore (k+1)-itemsets. First, the set of frequent 1-itemsets is found, then, frequent 2-itemsets, and so on, until no more frequent k-itemsets can be found.

Step 3: Create Association Rules
