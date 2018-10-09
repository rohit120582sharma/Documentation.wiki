# Introduction
A data structure that contains a **head**, **tail** and **length** property.

Linked Lists consist of nodes, and each **node** has a **value** and a **pointer** to another node or null.

Singly Linked Lists are an excellent alternative to arrays when insertion and deletion at the beginning are frequently required

Arrays contain a built in index whereas Linked Lists do not

The idea of a list data structure that consists of nodes is the foundation for other data structures like Stacks and Queues

<br />


#### Comparisons with Arrays
* Lists
    * Do not have indexes!
    * Connected via nodes with a next pointer
    * Random access is not allowed
* Arrays
    * Indexed in order!
    * Insertion and deletion can be expensive
    * Can quickly be accessed at a specific index


#### Big O
* Insertion -   O(1)
* Removal -   It depends.... O(1) or O(N)
* Searching -   O(N)
* Access -   O(N)

***
<br />




#### Pushing
* Adding a new node to the end of the Linked List!
* Pseudocode
    * This function should accept a value
    * Create a new node using the value passed to the function
    * If there is no head property on the list, set the head and tail to be the newly created node
    * Otherwise set the next property on the tail to be the new node and set the tail property on the list to be the newly created node
    * Increment the length by one
    * Return the linked list


```JavaScript
class Node {
	constructor(value){
		this.value = value;
		this.next = null;
	}
}
class SinglyLinkedList {
	constructor(){
		this.head = null;
		this.tail = null;
		this.length = 0;
	}
	push(value){
		var newNode = new Node(value);
		if(!this.head){
			this.head = newNode;
			this.tail = newNode;
		}else{
			this.tail.next = newNode;
			this.tail = newNode;
		}
		this.length++;
		return this;
	}
}
```

<br />

#### Popping
* Removing a node from the end of the Linked List!
* 
    * 
    * 
    * 
    * 


