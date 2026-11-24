## 1. Introduction: What are Data Structures?
A data structure is a way of organizing and storing data so that a program can access and manage it efficiently.

For example, imagine building an application that needs to manage:
- Browser history.
- Customers waiting to be served.
- Tasks waiting to be processed.
- Actions that users might want to undo.
## Two common data structures are:
1. Stack — Last In, First Out (LIFO).
2. Queue — First In, First Out (FIFO).

## 2. Stacks: Last In, First Out (LIFO)
LIFO
A stack follows the Last In, First Out principle.

Imagine a pile of plates. You place one plate down, then another on top of it. When you need a plate, you take the one at the top.

The last plate added is the first one removed.

For example:
1. Add Plate 1.
2. Add Plate 2.
3. Add Plate 3.
4. Remove a plate.
The first plate removed will be Plate 3.

## Stack operations in Ruby
Ruby arrays provide two important methods for implementing stacks.

## Method	Purpose
push	Adds an item to the end of an array.
pop	Removes and returns the last item.

Example:
plates = []

plates.push("Plate 1")
plates.push("Plate 2")
plates.push("Plate 3")

puts plates.inspect


Output:
["Plate 1", "Plate 2", "Plate 3"]


Now remove a plate:
removed = plates.pop

puts removed


Output:
Plate 3


`Why Plate 3?`

Because pop always removes the last item in the array.
Understanding the Stack class
class StackOfPlates
  def initialize
    @stack = []
  end

  # Add a plate to the top
  def add_plate(plate)
    @stack.push(plate)
  end

  # Remove the top plate
  def remove_plate
    return "No plates left to remove!" if @stack.empty?

    @stack.pop
  end
end

plates = StackOfPlates.new

plates.add_plate("Plate 1")
plates.add_plate("Plate 2")

puts "Removed: #{plates.remove_plate}"


Output:
Removed: Plate 2


## Understanding the code:
- initialize creates an empty array whenever a new stack object is created.
- @stack stores the plates.
- add_plate adds a plate using push.
- remove_plate removes the most recently added plate using pop.
- empty? checks whether the stack contains any items.
The following line is particularly important:
return "No plates left to remove!" if @stack.empty?


It checks whether the stack is empty before attempting to remove an item.

This is an example of defensive programming.

## 3. Queues: First In, First Out (FIFO)
FIFO
A queue follows the First In, First Out principle.

Imagine people waiting in line at a bank.

The first person to arrive is normally the first person served.

For example:
1. Valentine joins the queue.
2. Brian joins the queue.
3. Grace joins the queue.
4. Valentine is served first.
The first person who enters is the first person who leaves.
Queue operations in Ruby
Ruby arrays provide two important methods for implementing queues.
Method	Purpose
push	Adds an item to the end.
shift	Removes and returns the first item.

Example:
people = []

people.push("Valentine")
people.push("Brian")
people.push("Grace")

puts people.inspect


Output:
["Valentine", "Brian", "Grace"]


Now serve the first person:
served = people.shift

puts served


Output:
Valentine


Why Valentine?

Because shift removes the first item in the array.
Important queue terminology
- Enqueue: Adding an item to a queue.
- Dequeue: Removing an item from a queue.
Understanding the Queue class
class QueueOfPeople
  def initialize
    @queue = []
  end

  # Add a person to the end
  def enqueue_person(person)
    @queue.push(person)
  end

  # Remove the first person
  def dequeue_person
    return "No people left to dequeue!" if @queue.empty?

    @queue.shift
  end
end

people = QueueOfPeople.new

people.enqueue_person("Person 1")
people.enqueue_person("Person 2")

puts "Removed: #{people.dequeue_person}"


Output:
Removed: Person 1


## Understanding the code:
- initialize creates an empty queue.
- enqueue_person adds someone to the end.
- dequeue_person removes the person at the beginning.
- empty? checks whether the queue has any people.

## 4. Stack vs Queue
This is the most important comparison in this lesson.
Feature	Stack	Queue
Principle	LIFO	FIFO
Add operation	push	push
Remove operation	pop	shift
Removal position	End	Beginning
Example	Pile of plates	Bank queue

The same Ruby array can behave as either a stack or a queue.
# STACK
items = []

items.push("A")
items.push("B")

puts items.pop
# B


# QUEUE
items = []

items.push("A")
items.push("B")

puts items.shift
# A


The difference is the method used to remove an item.

## 5. Where Are Stacks Used?
A. Undo systems
Text editors use stacks to manage actions.

Imagine typing:
1. Hello
2. How are you?
3. Welcome!
If you press Undo, the most recent action is reversed first.
B. Function calls and recursion
Ruby uses a call stack to keep track of active method calls.

When a method calls another method, the new call is handled before returning to the previous one.
C. Browser history
A stack-like history can help a browser return to the most recently visited page.
D. Expression evaluation
Stacks are used to evaluate mathematical expressions and process expressions in programming languages.

## 6. Where Are Queues Used?
A. Print jobs
When several people send documents to a printer, the documents can be printed in the order they were submitted.
B. Task scheduling
Applications can place tasks in a queue and process them in arrival order.
C. Breadth-First Search (BFS)
BFS is an algorithm used to explore graphs and trees.

It uses a queue to visit nearby nodes before moving to nodes further away.
D. Event queues
Applications can place events in a queue and process them sequentially.
E. Customer service
Customers are served in the order they arrive, unless a priority system changes that order.

## 7. Combining Stacks and Queues in One Application
Imagine building a text editor that supports:
- Undo functionality.
- Document printing.
We can use a stack for Undo and a queue for printing.
class TextEditor
  def initialize
    @stack = []  # Stores undo actions
    @queue = []  # Stores print jobs
  end

  # Record a change
  def make_change(action)
    @stack.push(action)
  end

  # Undo the latest change
  def undo_change
    return "No changes to undo!" if @stack.empty?

    @stack.pop
  end

  # Add a document to the print queue
  def add_to_print(document)
    @queue.push(document)
  end

  # Print the first document
  def print_document
    return "No documents in print queue!" if @queue.empty?

    @queue.shift
  end
end

editor = TextEditor.new

editor.make_change("Changed font size")
editor.make_change("Inserted image")

puts "Undo: #{editor.undo_change}"

editor.add_to_print("Proposal.docx")
editor.add_to_print("Report.xlsx")

puts "Print: #{editor.print_document}"


Output:
Undo: Inserted image
Print: Proposal.docx


# Why does this happen?
- The stack removes the most recent change first.
- The queue processes the oldest print job first.
We use two different data structures because the two operations have different requirements.

## 8. Four Important Ruby Array Methods
Make sure you understand these four methods.
Method	What it does	Example
push	Adds an item to the end	items.push("A")
pop	Removes the last item	items.pop
shift	Removes the first item	items.shift
empty?	Checks whether an array is empty	items.empty?

Important: When an array is empty, both pop and shift return nil. That's why we check empty? before removing an item in our examples.