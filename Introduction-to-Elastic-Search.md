**Introduction**

Elasticsearch is a distributed, free and open search and analytics engine for all types of data, including textual, numerical, geospatial, structured, and unstructured. Elasticsearch is built on Apache Lucene and was first released in 2010 by Elasticsearch N.V. (now known as Elastic). Known for its simple REST APIs, distributed nature, speed, and scalability, Elasticsearch is the central component of the Elastic Stack, a set of free and open tools for data ingestion, enrichment, storage, analysis, and visualization. Commonly referred to as the ELK Stack.

The ELK Stack:
Elasticsearch
Logstash
Kibana

the Elastic Stack now includes a rich collection of lightweight shipping agents known as Beats for sending data to Elasticsearch.

Key concepts or important terms used in Elasticsearch, which are - 
- Node
- Cluster
- Document
- Index
- Shard
- Replicas
- Type
- Mapping

Node:
- A node is an instance of Elasticsearch, which is used to store data. It creates when an Elasticsearch instance starts running. In simple words, it refers to a running instance of Elasticsearch. A node is identified by its name for administration purposes.

Cluster:
- The cluster is a set of one or more nodes that works together to hold the data. Clusters provide search capabilities and joined indexing across all nodes for entire data. Basically, it is a group of systems that runs the Elasticsearch engine.

Similar to the node, it is also identified by a name for administration purposes. The default name of the cluster is elasticsearch.

Document
- The document is a collection of fields in a unique way, as defined in JSON format. It is used to store the data that resides inside the Elasticsearch index. So, it can be indexed. Every document belongs to a type and associated with a unique identifier (UID). It is expressed in [JSON](https://www.javatpoint.com/json-tutorial) (Key: Value) pair. In [RDBMS](https://www.javatpoint.com/what-is-rdbms), a document is represented as a row in a table.

**In Elasticsearch terms, Document = Row, Field = Column, Index = Table, and Cluster = Database.**

Index
- Index is a group of different types of documents. It helps to perform search, update, and delete operation as well as indexing. In a relational database, an index is represented as a table, which means the index is analogous to a table in RDBMS.

Elasticsearch allows to define various indexes in a single cluster. To improve the performance, index uses the concept of shards.

Shard
- A large amount of data can be stored using a cluster, but it can exceed the capability of a single server. To overcome this problem, Elasticsearch allows your index to be divided into several pieces, called shard. So, divide your index into several pieces to create shards. You can define the number of required shards while creating an index.

While creating an index, the number of required shards can be defined. Each shard is independent and fully functional.

Replicas
- Replicas are an additional copy of shards. They perform queries just like a shard. Elasticsearch enables the users to create replicas of their indexes and shards.

Elasticsearch provides replicas to avoid any type of failure and helps to enhance the availability of data in case of failure. The failure can be like - a node or shard is going to offline for some reason. Replication not only increases the availability of data but also improve the performance of search by executing parallel search operation in these replicas.

Type
- In Elasticsearch, a type is defined for documents that have a common set of fields. It is a logical category of index whose semantics depends on users.

Mapping
- In Elasticsearch, each index has a mapping associated with it, which is a schema-definition of the data that can be held by each individual document in an index. Mapping can be automatically done or can also be created manually for the index. When the data is pushed to an index, the mapping is automatically added.

Comparison between ES and RDBMS
- In Elasticsearch (ES), a document is similar to the row in RDBMS (Relational Database). The collection of rows creates a table, which is called index in Elasticsearch. Let us compare the terms used in Elasticsearch with RDBMS.

Elasticsearch | RDBMS
- Document = Row
- Field = Column
- Index = Table
- Cluster = Database