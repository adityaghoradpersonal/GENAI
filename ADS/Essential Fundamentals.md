
These introductory notes cover only the foundational concepts needed to study your question bank. More specific concepts will be explained within their respective answers.

## **1. What is a distributed system?**

A distributed system is a collection of independent computers connected through a network that communicate and coordinate with each other to perform tasks, often appearing to the user as a single system.

Each computer participating in the system is called a **node**. A node has its own processor, memory, storage and operating system.

**Examples:** Distributed databases, cloud computing, blockchain and distributed file systems.

## **2. Why use distributed systems?**

- **Scalability:** Increase system capacity by adding more nodes.
    
- **Fault tolerance:** Continue functioning even when some nodes fail.
    
- **Availability:** Keep services accessible despite individual node failures.
    
- **Parallel processing:** Divide computations among multiple nodes for faster execution.
    
- **Resource sharing:** Share data, storage and computational resources across machines.
    

## **3. Fundamental characteristics**

Unlike a centralized system, distributed systems have three important characteristics:

- **Concurrency:** Multiple nodes can perform operations simultaneously.
    
- **No global clock:** Each node has its own clock, making exact event ordering difficult.
    
- **Independent failures:** Individual nodes or network connections can fail while the remaining system continues operating.
    

These characteristics create most of the problems studied in ADS.

## **4. Essential terminology**

|Term|Meaning|
|---|---|
|Node|An individual computer participating in a distributed system.|
|Message passing|Communication between nodes by sending and receiving messages over a network.|
|Network topology|The arrangement of nodes and connections in a network.|
|Latency|Time taken to transmit data or receive a response.|
|Replication|Maintaining copies of the same data on multiple nodes.|
|Partitioning (Sharding)|Dividing data into smaller portions and storing them across different nodes.|
|Network partition|A communication failure that prevents groups of nodes from communicating with each other.|
|Consistency|Guarantees about the values and ordering of data operations observed by different clients or nodes.|
|Consensus|The process through which distributed nodes agree on a common value or decision.|
|Leader|A node responsible for coordinating certain operations among other nodes.|
|Quorum|A sufficient number of participating nodes required to approve an operation, often a majority.|
|Fault tolerance|The ability of a system to continue operating despite failures.|
|Synchronization|Coordinating operations, events or state across multiple nodes.|

## **5. Replication vs partitioning**

**Replication**

Same data copied across nodes for reliability and availability.

**Partitioning**

Different portions of data stored across nodes for scalability.

Both techniques can be used together. Note that data partitioning is intentional, whereas a network partition is a communication failure.

## **6. Fundamental challenges in distributed systems**

Consider a distributed banking system where multiple servers maintain copies of account balances.

|Problem|Related concept in the question bank|
|---|---|
|How do nodes spread information efficiently?|Gossip Protocol (Q1)|
|How do nodes determine the order of events without a common clock?|Logical and Vector Clocks (Q2)|
|How can nodes be connected with minimum total connection cost?|Distributed MST (Q3, Q4)|
|What guarantees should clients receive when accessing replicated data?|Consistency Models (Q5)|
|What happens when communication between nodes fails?|CAP Theorem (Q6)|
|How do nodes agree on decisions and updates?|Raft and Paxos (Q7, Q8)|
|How can nodes maintain a trustworthy shared transaction history?|Blockchain (Q9)|
|How can large computations be distributed across machines?|Condor and DryadLINQ (Q10)|

**Central idea of ADS:** Once computation and data are distributed across multiple independent machines, communication, coordination, consistency and failure handling become significantly more challenging. Advanced Distributed Systems studies the algorithms, protocols and architectures designed to solve these problems.

This is sufficient introductory knowledge for starting your question bank. There is no need to study the specific algorithms or protocols separately before reading their respective answers.