# Introduction
* **Data**
    * A fact which can be stored
* **Database**
    * A collection of relative data. A logically coherent collection of data with some inherent meaning.
    * It represents some aspect of the real world, called the universe of discourse.
* **DBMS**
    * A software tool to organize (create, retrieve, update and manage) data in a database. In other words, a set of programs to create and manipulate a database.
    * It is an interface between user and database.
    * It is a software through which we can execute SQL queries.
    * Oracle, MySql, Microsoft SQL servers are popular Database Management Systems.

### References
* [Youtube - DBMS tutorials](https://www.youtube.com/watch?v=1057YmExS-I&list=PLEbnTDJUr_Ic_9b4PcKmlae41cyxEefot&index=1)
* [http://www.geeksengine.com/database/design/data-integrity.php](http://www.geeksengine.com/database/design/data-integrity.php)
* [https://www.tutorialcup.com/dbms/constraints.htm](https://www.tutorialcup.com/dbms/constraints.htm)
***








# DBMS Features
Database systems are meant to handle a large collection of information. Management of data involves both defining structures for storage of information and providing mechanisms that can do the manipulation of those stored information. Moreover, the database system must ensure the safety of the information stored, despite system crashes or attempts at unauthorized access.


#### Advantages of DBMS
* **Data independence -** Application programs should be as free or independent as possible from details of data representation and storage. DBMS can supply an abstract view of the data for insulating application code from such facts.
* **Efficient data access -** DBMS utilizes a mixture of sophisticated concepts and techniques for storing and retrieving data competently and this feature becomes important in cases where the data is stored on external storage devices.
* **Data integrity and security -** If data is accessed through the DBMS, the DBMS can enforce integrity constraints on the data.
* **Data administration -** When several users share the data, integrating the administration of data can offer major improvements. Experienced professionals understand the nature of the data being managed and can be responsible for organizing the data representation to reduce redundancy and make the data to retrieve efficiently.


#### DBMS Functions
* **Defining a database -** It involves specifying the structures, the data types, and constraints of the data to be stored in the database.
* **Constructing a database -** It means storing the data on some storage medium that is controlled by the DBMS.
* **Manipulating a database -** It includes functions such as retrieving data from the database and updating the database.
* **Sharing a database -** It allows multiple users and programs to access the database simultaneously.
* **Protecting and maintaining a database**


#### DBMS Schema
A schema can be defined as the design of a database. The overall description of the database is called the database schema. A database schema is the skeleton structure that represents the logical view of the entire database. It defines how the data is organized and how the relations among them are associated. It formulates all the constraints that are to be applied to the data. It contains a descriptive detail of the database, which can be depicted by means of schema diagrams. It is designed when the database doesn't exist at all. A database schema does not contain any data or information.


#### DBMS Instance
A database instance is a state of operational database with data at any given time. It contains a snapshot of the database. Database instances tend to change with time. A DBMS ensures that its every instance (state) is in a valid state, by diligently following all the validations, constraints, and conditions that the database designers have imposed.


#### DBMS Catalog
Contains the complete definition or description of the database structure and constraints. The information stored in the DBMS catalog is called `meta-data`.


#### DBMS Languages
* **DDL -** The language by which database-schema is defined is called DDL(Data Definition Language). Consistency constraints which should be satisfied by data values stored in the database can be specified by DDL.
* **DML -** The language by which users manipulate or access data stored in database is called DML(Data Manipulation Language).
***








# Data Model
It is a representation of data. There are different types of model:
* **Entity-Relationship Model (ER Model) -** It's a high-level or conceptual view of your data as a diagram. It is mainly used in the requirement analysis phase.
* **Relational Model -** It's a representational or implementation view in a table format specially for database designer/programmers.
* **Low-Level or Physical Model -** It's a low-level view of your data that how it will be stored in hard-disk. It is stored as per data structure, data types, and their constraints.
***








# Entity-Relationship Model (ER Model)
In software design, the way UML diagrams play the role; In database design, ER diagrams play the same role. There are various things in ER diagram:

## Entity
An entity is any person, place, or thing to be recorded in a database. Any noun is represented as an entity like Person, Student etc.

![Entity Types](https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/ER-entity-types..png)

There are different types of entities:
* **Strong entity**
    * If an entity is having key attributes to identify uniquely than such an entity is called a strong entity.
* **Weak entity**
    * If an entity is not having any key attributes to identify uniquely than such an entity is called a weak entity.
    * To overcome a unique identity problem, every weak entity has to be related to a strong entity through a relationship which is called `Identifying Relationship`. This relationship is mandatory.


## Attribute
It is a property of an entity. An entity is represented by a set of attributes, that is descriptive properties possessed by all members of an entity set. They are used to describe an entity or a relationship even better. The more attributes we have, the more description of an entity or a relation.

![Attributes](https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/ER-attributes.png)

There are different types of attributes:
* **Simple vs Composite attributes**
    * Simple cannot be divided further. It is also called `Atomic` attribute. Composite is just opposite.
* **Single-valued vs Multi-valued attributes**
* **Stored vs Derived attributes**
* **Complex attributes**
    * It is a Composite attribute as well as Multi-values attribute.


## Relationship
A relationship is a set of associations between one or more entity types. Each relationship is given a name that describes its function. Any verb is represented as relationship like `A [Person] <owns> a [Car]`, `An [Employee] <works for> a [Department]` etc.

![Relationship](https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/ER-relationship.png)

Relationship has some characteristics:
* **Degree**
    * How many entities are participating in each relationship is called degree like `Binary Degree`, `Ternary Degree` etc.
* **Cardinality-Ratio**
    * Maximum number of relationships in which each entity can participate
* **Participation/Existence**
    * It is also called Minimum-Cardinality-Ratio.
    * Minimum number of relationships in which each entity can participate.
    * Both Cardinality-Ratio & Minimum-Cardinality-Ratio are structural-constraints.
    * Minimum-Cardinality-Ratio is also an existence-constraint.

There are four types of relationships:
* **One-to-one**
    * When only a single instance of an entity is associated with the relationship, it is termed as ‘1:1’.
* **One-to-many**
    * When more than one instance of an entity is related and linked with a relationship, it is termed as ‘1:N’.
* **Many-to-many**
    * When more than one instance of an entity on the left and more than one instance of an entity on the right can be linked with the relationship, then it is termed as N:N relationship.
***








# Relational Model
The Relational model is the primary data model, which is used widely around the world for data storage and processing. This model is simple and it has all the properties and capabilities required to process data with storage efficiency.


## Concepts
* **Table**
    * In the Relational model, relations are saved in the format of `Tables`. This format stores the relation among entities. The smallest unit of information in a database is called a `field`. Fields are grouped together to form `records`. Records are then grouped together to form `tables`.
* **Key**
    * **key** - Any attribute in the table which uniquely identifies each record in the table is called key. It can be a single attribute or a combination of attributes.
    * **super key** - Combination of keys which uniquely identifies each record in the table is called super key. In super key, some keys have redundancy.
    * **candidate key** - A super key without redundancy. The candidate key is the minimal super key which cannot be reduced.
    * **primary key** - Each table may have one or more candidate keys, but one candidate key is unique, and it is called the primary key. If a primary key is a system/database generated value, it is referred to as a `synthetic key` or a `surrogate key`.
    * **composite key** - When one value does not uniquely identify a row, but two values do, where we'd combine two column values to create a unique primary key which is called composite key. Now, it's true, it might sometimes be more useful or even just more convenient to generate a `surrogate primary key` column anyway. But composite keys can be a useful technique and you will run into them from time to time. One place you will see them, later on, is they're used when we're joining tables together to create many to many relationships.
    * **foreign key** - A foreign key is a field (or collection of fields) in one table that uniquely identifies a row of another table or the same table. In simpler words, the foreign key is defined in a second table, but it refers to the primary key or a unique key in the first table.
* **Relationship**
    * The tables for a relational database are linked to each other through the use of `keys`. Each table may have one `primary key` and any number of `foreign keys`. A `foreign key` is simply a `primary key` from one table that has been placed in another table.
* **Transaction**
    * A transaction is a combined unit of work. On a computing system, a classic example of transactions is a banking system. Imagine that you log on to your bank's website and you want to transfer $2,000 from one of your accounts to another. Now that's going to require two updates to this data, one to subtract $2,000 from the savings account and the other to add $2,000 to the checking account. Either both of these things happen or neither of them do, and the first change will be reversed instantly by the database if any part of the transaction fails.
    * Now there's a common acronym that you'll come across when working with transactions in a database, ACID, A-C-I-D. A transaction must be atomic, consistent, isolated, and durable.

![Relational Model](https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/relational-model.jpg)
***








# Data Integrity & Constraints
## Constraints
Database Constraints are declarative integrity rules of defining table structures. They include the following 7 constraint types:
* **Domain constraints**
    * The Domain constraints defines the type of data, data length, and a few other attributes which are specifically associated with the type of data in a column. The column does not accept values of any other data type.
    * Domain constraints are user defined data type and we can define them like this:
`Domain Constraint = data type + Constraints (NOT NULL / UNIQUE / PRIMARY KEY / FOREIGN KEY / CHECK / DEFAULT)`
* **DEFAULT**
    * The DEFAULT constraint provides a default value to a column when there is no value provided while inserting a record into a table.
* **NOT NULL**
    * NOT NULL constraint makes sure that a column does not hold NULL value. When we don’t provide value for a particular column while inserting a record into a table, it takes NULL value by default.
* **CHECK**
    * This defines a validation rule for the data values in a column so it is a user-defined data integrity constraint. This rule is defined by the user when designing the column in a table.
* **PRIMARY KEY**
    * This is the unique identifier of the table. Each row must have a distinct value. The primary key can be either a sequentially incremented integer number or a natural selection of data that represents what is happening in the real world (e.g. Social Security Number). NULL values are not allowed in primary key values.
* **FOREIGN KEY**
    * This defines how referential integrity is enforced between two tables.
* **UNIQUE**
    * This defines that the values in a column must be unique and no duplicates should be stored.
    * Sometimes the data in a column must be unique even though the column does not act as Primary Key of the table. For example `CategoryName` column is unique in categories table but `CategoryName` is not primary key of the table.


## Data Integrity
Data integrity refers to the accuracy, consistency, and reliability of data that is stored in the database. Data integrity is enforced by database constraints.

The whole purpose of constraints is to maintain the data integrity during an update/delete/insert into a table. The major types of integrity constraints are:
#### Domain Integrity
Enforced by Domain constraint.

#### Row Integrity
Enforced by PRIMARY KEY, UNIQUE constraints.

#### Column Integrity
It is different from domain constraint as here it checks for the validity of the data being entered- like correct age is being entered. Enforced by Domain, DEFAULT, NOT NULL, CHECK, FOREIGN KEY constraints.

#### Referential Integrity
A referential integrity rule is a rule defined on a key (a column or set of columns) in one table that guarantees that the values in that key match the values in a key in a related table (the referenced value).

The rule states that if there is a foreign key in one relation, either each foreign key value must match a primary key value in the other table or else the foreign key value must be null.

Referential integrity is defined at the database design time and enforced by FOREIGN KEY constraint when creating table relationships between tables. It will raise errors if the rules are violated.

Referential integrity also includes the rules that dictate what types of data manipulation are allowed on referenced values and how these actions affect dependent values. The rules associated with referential integrity are:
* **Restrict**: Disallows the update or deletion of referenced data.
* **Set to Null**: When referenced data is updated or deleted, all associated dependent data is set to NULL.
* **Set to Default**: When referenced data is updated or deleted, all associated dependent data is set to a default value.
* **Cascade**: When referenced data is updated, all associated dependent data is correspondingly updated. When a referenced row is deleted, all associated dependent rows are deleted.
* **No Action**: Disallows the update or deletion of referenced data. This differs from RESTRICT in that it is checked at the end of the statement, or at the end of the transaction if the constraint is deferred. (**Oracle** uses No Action as its `default` action.)

#### User-Defined Integrity
It is enforced by CHECK constraint.
***








# Normalization
Normalization should be carried out for every database to make it easier, and more reliable to work with.

It is a set of rules/guidelines/technique that is used while designing a database. These rules help to remove all the redundancies and anomalies.

It split a large table into smaller tables and define relationships between them to increases the clarity in organizing data, reduces redundancy, and query them efficiently and effectively.

It removes all the duplication issues and incorrect data issues, helping to have a well-designed database.

Normalization is divided into following normal forms where each Normal-Form has some formal criteria which relation should satisfy to being in:
* **First Normal Form (1NF)**
    * Each column/field must have a unique name.
    * Each column/field should contain one value, just one value, and there should be no repeating groups.
    * Values for each attribute is atomic. No multi-value.
    * All entries in any column must be of the same kind/type.
    * No rows should have the repeating group of column values.
    * No two rows are identical.
* **Second Normal Form (2NF)**
    * Second Normal Form is only ever a problem when we're using a composite primary key. That is, a primary key made of two or more columns.
    * Every non-key field should be fully and functionally dependent on the entire primary key.
    * No non-key values based on just part of a composite key.
* **Third Normal Form (3NF)**
    * A transitive dependency in a table is a functional dependency between two or more non-key attributes.
    * No non-key field is dependent on any other non-key field.

