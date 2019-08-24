# Stacks and Queues
A stack is a data structure that consists of Nodes. Each Node references the next node in the stack, but does not reference it’s previous.

**Common terminology for a stack is**
* Push - Nodes or items that are put into the stack are pushed
* Pop - Nodes or items that are removed from the stack are popped
* Top - This is the top of the stack.
* Peek - When you Peek you will view the Top node in the stack. If the stack is empty, and you don’t Peek, you will receive a _NullReferenceException_ if you attempt to Pop.

from my understanding, stacks are always O(1) because you are always moving things at the same time. So you have to **push **it into the stack and then reassign the top to a newly added node. 
 
after reassign the next node for the new stack, you have to change the top reference to the newly added node so you know its the top.

**pop O(1)** will be removing the nope from the top. top get reassinged to the node below and then the top is returned to user. 
The first step of removing a node from the stack is to create a reference named Temp that points to the same node that Top points to.
Once you have created the new reference type, you now need to re-assign Top to the value that the Next property is referencing. In our visual, we can see that the Next property is pointing to Node4. We will re-assign Top to be Node4 (in the example).

# What is a Queue

**Common terminology for a queue is**

* Enqueue - Nodes or items that are added to the queue.
* Dequeue - Nodes or items that are removed from the queue.
* Front - This is the front/first node of the queue.
* Rear - This is the rear/last node of the queue.
* Peek - When you Peek you will view the Top node in the stack. If the stack is empty, and you don’t Peek, you will receive a NullReferenceException

 