	+ Introduction
		+ Data - A fact which can be stored
		+ Database - A collection of relative data
		+ DBMS - A set of programs to create and manipuate a database


	+ Data Model
		+ It is a representation of data.
		+ There are different types of model:
			+ Entity Relationship Model (ER Model)
				+ It's a high-level view of your data as diagram
			+ Relation Model
				+ It's a representational view in a table format specially for database designer/programmers
			+ Logical Model
				+ It describes data structure, types, and constrains


	+ Entity Relationship Model
		+ Entity
			+ It is a thing or object in real world. Any noun is represented as Entity like Person, Student etc.
		+ Attributes
			+ It a property of an entity
			+ They are used to describe a entity or relationship even better. The more attributes we have, the more description about a entity.
			+ There are different types of attributes
				+ Simple vs Composite attributes
					+ Simple cannot be devided further. It is also called Atomic attribute. Composite is just opposite.
				+ Single valued vs Multi valued attributes
				+ Stored vs Derived attributes
				+ Complex attributes
		+ Relationship
			+ It is an association of one or more entities. Any verb is represented as Relationship like `A [Person] {owns} a [Car]`, `An [Employee] {works for} a [Department]` etc.
			+ Relationship has some characteristics
				+ Degree
					+ How many entities are participating in each relationship is called Degree like Binary Degree, Tirnary Degree
				+ Cardinality-Ratio
					+ Maximum number of relationships in which each entity can paticipate
				+ Participation/Existence
					+ It is also called Minimum-Cardinality-Ratio
					+ Minimum number of relationships in which each entity can paticipate
					+ Both Cardinality-Ratio & Minimum-Cardinality-Ratio are structural-constaints
					+ Minimum-Cardinality-Ratio is also a existence-constaints