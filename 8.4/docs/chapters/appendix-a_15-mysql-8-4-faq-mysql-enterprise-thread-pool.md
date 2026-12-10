# A.15 MySQL 8.4 FAQ: MySQL Enterprise Thread Pool

> Chapter: Appendix A MySQL 8.4 Frequently Asked Questions | Source PDF pages: 5510–5510

A.14.14.Does replication work on mixed hardware architectures (for example, the source runs on a 64-bit
machine while replicas run on 32-bit machines)?
Yes.

## A.15 MySQL 8.4 FAQ: MySQL Enterprise Thread Pool

A.15.1 What is the Thread Pool and what problem does it solve? ................................................... 5478
A.15.2 How does the Thread Pool limit and manage concurrent sessions and transactions for optimal
performance and throughput? .............................................................................................. 5478
A.15.3 How is the Thread Pool different from the client side Connection Pool? ................................. 5478
A.15.4 When should I use the Thread Pool? .................................................................................. 5479
A.15.5 Are there recommended Thread Pool configurations? .......................................................... 5479
A.15.1.What is the Thread Pool and what problem does it solve?
The MySQL Thread Pool is a MySQL server plugin that extends the default connection-handling
capabilities of the MySQL server to limit the number of concurrently executing statements/queries
and transactions to ensure that each has sufficient CPU and memory resources to fulfill its task. For
MySQL 8.4, the Thread Pool plugin is included in MySQL Enterprise Edition, a commercial product.
The default thread-handling model in MySQL Server executes statements using one thread
per client connection. As more clients connect to the server and execute statements, overall
performance degrades. The Thread Pool plugin provides an alternative thread-handling model
designed to reduce overhead and improve performance. The Thread Pool plugin increases server
performance by efficiently managing statement execution threads for large numbers of client
connections, especially on modern multi-CPU/Core systems.
For more information, see Section 7.6.3, “MySQL Enterprise Thread Pool”.
A.15.2.How does the Thread Pool limit and manage concurrent sessions and transactions for optimal
performance and throughput?
The Thread Pool uses a “divide and conquer” approach to limiting and balancing concurrency.
Unlike the default connection handling of the MySQL Server, the Thread Pool separates
connections and threads, so there is no fixed relationship between connections and the threads
that execute statements received from those connections. The Thread Pool then manages client
connections within configurable thread groups, where they are prioritized and queued based on the
nature of the work they were submitted to accomplish.
For more information, see Section 7.6.3.3, “Thread Pool Operation”.
A.15.3.How is the Thread Pool different from the client side Connection Pool?
The MySQL Connection Pool operates on the client side to ensure that a MySQL client does
not constantly connect to and disconnect from the MySQL server. It is designed to cache idle
connections in the MySQL client for use by other users as they are needed. This minimizes the
overhead and expense of establishing and tearing down connections as queries are submitted
to the MySQL server. The MySQL Connection Pool has no visibility as to the query handling
capabilities or load of the back-end MySQL server. By contrast, the Thread Pool operates on the
MySQL server side and is designed to manage the execution of inbound concurrent connections
and queries as they are received from the client connections accessing the back-end MySQL
database. Because of the separation of duties, the MySQL Connection Pool and Thread Pool are
orthogonal and can be used independent of each other.
MySQL Connection Pooling via the MySQL Connectors is covered in Chapter 31, Connectors and
APIs.
