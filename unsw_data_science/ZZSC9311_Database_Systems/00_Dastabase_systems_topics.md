# Database systems study notes

## Chapter 1: Data models and database design
* 1.1 Why databases exist
* 1.2 Three-schema architecture and data independence
* 1.3 Data models, schemas and states
* 1.4 The design process
* 1.5 ER model: entities
* 1.6 ER model: attributes
* 1.7 ER model: relationships
* 1.8 Constraints on relationships
* 1.9 Weak entities
* 1.10 Enhanced ER (EER): subclasses and inheritance
* 1.11 Notation: Chen vs. Crow's Foot
* 1.12 Worked example: scenario to ER, step by step

## Chapter 2: Relational model and ER mapping
* 2.1 Vocabulary
* 2.2 Rules every relation follows
* 2.3 Keys: from widest to narrowest
* 2.4 Integrity constraints: rules the DBMS enforces for you
* 2.5 NULL and three-valued logic
* 2.6 Relational algebra: the operations behind SQL
* 2.7 ER-to-relational mapping: the 7-step algorithm
* 2.8 Mapping specialisation (EER)

## Chapter 3: SQL
* 3.1 The parts of SQL
* 3.2 Creating tables (DDL)
* 3.3 Changing data (DML)
* 3.4 How a SELECT is evaluated
* 3.5 Filtering rows
* 3.6 Combining tables: joins
* 3.7 Aggregates and grouping
* 3.8 Set operations, sorting and limiting
* 3.9 A method for writing any query

## Chapter 4: Advanced SQL, schemas and PL/pgSQL
* 4.1 Subqueries: a query inside a query
* 4.2 Correlated subqueries
* 4.3 EXISTS, NOT EXISTS and for all questions
* 4.4 CTEs: naming the steps
* 4.5 Window functions: aggregates that keep every row
* 4.6 CASE and NULL helpers
* 4.7 Views
* 4.8 Schemas and the catalog
* 4.9 Why put code in the database?
* 4.10 SQL functions: the simplest kind
* 4.11 PL/pgSQL: structure
* 4.12 Ways to return results
* 4.13 Errors and exceptions
* 4.14 Dynamic SQL
* 4.15 Triggers
* 4.16 Functions vs procedures
* 4.17 Using SQL from programs

## Chapter 5: Schema analysis and normalisation
* 5.1 Seeing the problem: anomalies
* 5.2 Functional dependencies (FDs)
* 5.3 Reasoning with FDs: Armstrong's axioms
* 5.4 Attribute closure
* 5.5 Minimal (canonical) cover
* 5.6 The normal forms
* 5.7 Worked normalisation: from one big table to 3NF
* 5.8 Good decompositions: two properties
* 5.9 Algorithm: 3NF synthesis
* 5.10 Algorithm: BCNF decomposition
* 5.11 Classic case: 3NF but not BCNF
* 5.12 Multi-valued dependencies and 4NF (concept)
* 5.13 Denormalisation

## Chapter 6: Transactions, security and architectures
* 6.1 Transactions
* 6.2 ACID: the four guarantees
* 6.3 Transaction states
* 6.4 What goes wrong without concurrency control
* 6.5 Schedules and serialisability
* 6.6 Locking and two-phase locking (2PL)
* 6.7 Deadlock and starvation
* 6.8 Other concurrency control methods
* 6.9 SQL isolation levels
* 6.10 Recovery: surviving crashes
* 6.11 Security
* 6.12 Architectures
* 6.13 DBMS internals: Inside a DBMS
* 6.14 DBMS internals: How data is stored
* 6.15 DBMS internals: Buffer manager
* 6.16 DBMS internals: Indexes
* 6.17 DBMS internals: Query processing
* 6.18 DBMS internals: Algorithms for the main operations
* 6.19 DBMS internals: Query optimisation
