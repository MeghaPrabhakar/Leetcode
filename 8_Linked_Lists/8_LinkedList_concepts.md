# Linked Lists

## Linked List Cheat Sheet

<p align="center">
  <img src="https://raw.githubusercontent.com/MeghaPrabhakar/Leetcode/main/DSA%20%26%20LeetCode%20Roadmap%20Infographic.png" alt="Linked List Cheat Sheet - 7 Key Patterns">
</p>

## What is a Linked List?

A linear data structure where each node stores:

- A value
- A reference (pointer) to the next node

```text
head -> 10 -> 20 -> 30 -> None
```

## Key Operations

- Traverse: visit each node
- Insert / Delete: change links
- Reverse: flip the next pointers

## 7 Key Patterns

### 1. Traversal

Visit every node and process its value.

```python
curr = head
while curr:
    print(curr.val)
    curr = curr.next
```

Common uses: print nodes, find the length, sum values, search for a value.

### 2. Insertion / Deletion

Add or remove a node by changing links.

Insertion at the head:

```python
new_node.next = head
head = new_node
```

Deletion requires updating the previous node's `next` pointer.

Common LeetCode problems:

- Remove Duplicates from Sorted List
- Remove Element
- Add Two Numbers
- Copy List with Random Pointer
- Swap Nodes in Pairs

### 3. Reverse Linked List

Reverse the links so the list points in the opposite direction.

```python
prev = None
curr = head

while curr:
    nxt = curr.next
    curr.next = prev
    prev = curr
    curr = nxt

return prev
```

Common LeetCode problems:

- Reverse Linked List
- Reverse Linked List II
- Swapping Nodes in a Linked List

### 4. Fast / Slow Pointers

Use two pointers moving at different speeds:

- Slow moves one step
- Fast moves two steps

```python
slow = head
fast = head

while fast and fast.next:
    slow = slow.next
    fast = fast.next.next
```

Common uses:

- Find the middle of a list
- Detect a cycle
- Partition a list

### 5. Cycle Detection

A linked list has a cycle when a node eventually points to a previously visited node.

```python
slow = head
fast = head

while fast and fast.next:
    slow = slow.next
    fast = fast.next.next

    if slow == fast:
        return True

return False
```

Common LeetCode problems:

- Linked List Cycle
- Linked List Cycle II
- Happy Number

### 6. Merge Lists

Merge two sorted linked lists into one sorted linked list.

```python
dummy = tail = ListNode()

while list1 and list2:
    if list1.val <= list2.val:
        tail.next = list1
        list1 = list1.next
    else:
        tail.next = list2
        list2 = list2.next
    tail = tail.next

tail.next = list1 or list2
return dummy.next
```

Common LeetCode problems:

- Merge Two Sorted Lists
- Merge k Sorted Lists
- Sort List

### 7. Reordering Lists

Rearrange list nodes using traversal, reversal, and merging.

```text
Original:  1 -> 2 -> 3 -> 4 -> 5
Reordered: 1 -> 5 -> 2 -> 4 -> 3
```

Typical approach:

1. Find the middle
2. Reverse the second half
3. Merge both halves alternately

Common LeetCode problems:

- Reorder List
- Rotate List
- Swap Nodes in Pairs

## Practice Problems

| Pattern | Problems |
|---|---|
| Traversal | 876, 1290 |
| Insertion / Deletion | 237, 206 variants |
| Reverse | 206 |
| Fast / Slow | 876, 141, 142 |
| Cycle Detection | 141, 142 |
| Merge | 21, 23 |
| Reordering | 143 |
