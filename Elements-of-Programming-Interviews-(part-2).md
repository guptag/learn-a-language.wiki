# Stacks And Queues

# 10. Binary Trees

### 10.1 Test if a Binary Tree is balanced

A Balanced tree is said to be balanced if for each node in the tree, the difference in the height of its left and right subtrees is at most one. A perfect Binary Tree and Complete binary tree are balanced binary tress but the vice-versa is not true. 
Write a program that takes the root of the binary tree as input and checks whether the tree is balanced or not.

```
                 A 
            /         \
          B            K  
        /   \         / \ 
       C      H      L   O
      / \    / \    / \
     D   G  I   J   M  N
    / \
   E   F 
```

Solution: [typescript] [go]


### 10.2 Test if a binary tree is symmetric
A binary tree is symmetric if you can draw a vertical line through the root and then the left subtree is the mirror image of the right subtree. Write a program that checks whether a binary tree is symmetric.

```
             A(314)
          /          \
        B(6)         E(6)
        \            /
         C(2)       F(2)
          \         /
           D(3)    G(3)
      
```
Solution: [typescript] [go]

### 10.3 Compute the lowest common ancestor in a binary tree
Any two nodes in a binary tree have a common ancestor, namely the root. The lowest common ancestor(LCA) of any tow nodes in a binary tree is the node furthest from the root that is an ancestor of both nodes. LCA of M and N is K.

```
                 A 
            /         \
          B            K  
        /   \         / \ 
       C      H      L   O
      / \    / \    / \
     D   G  I   J   M  N
    / \
   E   F 
```
Solution: [typescript] [go]

### 10.4 Compute the Lowest Common ancestor when nodes have parent pointers
Given two nodes in a binary tree, design an algorithm that computes their LCA. Assume that each node has a parent pointer.

Solution: [typescript] [go]

### 10.5 Sum the Root-To-Leaf paths in a binary tree
Consider a binary tree in which each node contains a binary digit. A root-to-leaf path can be associated with a binary number - the Most Significant Bit is at the root. As an example, below binary tree represents the numbers (1000) base 2, (1001) base 2, (10110) base 2, (110011) base 2, (11000) base 2 and (1100) base 2

```
                                                      A (0)
                                               /                \
                                         B(0)                     I(1)
                                      /       \                /       \
                                     C(0)      F(1)          J(0)       O(0)
                                   /   \          \            \          \
                                  D(0)  E(1)       G(1)        K(0)       P(0)
                                                  /           /   \
                                                 H(0)       L(1)  N(0)
                                                             \
                                                             M(1)
``` 
Solution: [typescript] [go]

### 10.6 Find a root to leaf path with the specified sum
You are given a binary tree where each node is labeled with the integer. The path weight of a node in such a tree is the sum of the integers on the unique path from the root to that node. In the below tree, the path weight of E is 591. Write a program which takes as input an integer and a binary tree with integer node weights, and checks if there exists a leaf whose path weight equals the given integer.

```
                                                      A(314)
                                               /                \
                                         B(6)                     I(1)
                                      /       \                /       \
                                    C(271)   F(561)          J(2)      O(271)
                                   /   \          \            \          \
                                 D(28)  E(0)      G(3)        K(1)       P(28)
                                                  /           /   \
                                                H(17)      L(401) N(257)
                                                             \
                                                            M(641)
```
Solution: [typescript] [go]


### 10.7 Compute the Kth node in an InOrder Traversal

Solution: [typescript] [go]

### 10.8 Implement an InOrder Traversal with O(1) Space
Write a non-recursive program for computing the inorder traversal sequence for a binary tree. Assume nodes have parent fields.

Solution: [typescript] [go]

### 10.9 Compute the Successor
The successor of a node in a binary tree is the node that appears immediately after the given node in an in-order traversal. For example, in the below tree, the successor of G is A, and the success of A is J.
Design an algorithm that computes the successor of node in a binary tree. Assume that each node stores it parent.

```
                                                      A(314)
                                               /                \
                                         B(6)                     I(1)
                                      /       \                /       \
                                    C(271)   F(561)          J(2)      O(271)
                                   /   \          \            \          \
                                 D(28)  E(0)      G(3)        K(1)       P(28)
                                                  /           /   \
                                                H(17)      L(401) N(257)
                                                             \
                                                            M(641)
```
Solution: [typescript] [go]

### 10.10 Reconstruct a binary tree from traversal data
Many different binary trees yield the same sequence of keys in an in-order, preorder or postorder traversal. However, given the inorder traversal and one of any two other traversal orders of a binary tree, there exists a unique binary tree that yields those orders, assuming each node holds a distinct key. For example, the unique binary tree whose in-order traversal sequence is <F,B,A,E,H,C,D,I,G> and whose preorder traversal sequence is <H,B,F,E,A,C,D,G,I> is given in the below diagram.
```
                                                 H
                                          /            \
                                         B              C
                                      /    \           /  \
                                     F      E              D 
                                   /  \    /  \           / \
                                          A                  G
                                        /  \                /  \
                                                           I
                                                          / \
```
Solution: [typescript] [go]

### 10.11 Reconstruct a binary tree from a pre-order traversal with markers
The pre-order traversal computation is modified to mark where a left or right child is empty. For example, the binary tree below yields the following preorder traversal sequence:
<H, B, F, null, null, E, A, null, null, null, C, null, D, null, G, I, null, null, null>

Design an algorithm for reconstructing a binary tree from a pre-order traversal visit sequence that uses null to mark empty children.

```
                                                 H
                                          /            \
                                         B              C
                                      /    \           /  \
                                     F      E              D 
                                   /  \    /  \           / \
                                          A                  G
                                        /  \                /  \
                                                           I
                                                          / \
```
Solution: [typescript] [go]

### 10.12 Form a Linked List from the  leaves of a binary tree

Give the below binary tree, compute a linked list from the leaves of the binary tree. The leaves should appear in left-to-right order, the function should return <D,E,H,M,N,P>

```
                                                      A (0)
                                               /                \
                                         B(0)                     I(1)
                                      /       \                /       \
                                     C(0)      F(1)          J(0)       O(0)
                                   /   \          \            \          \
                                  D(0)  E(1)       G(1)        K(0)       P(0)
                                                  /           /   \
                                                 H(0)       L(1)  N(0)
                                                             \
                                                             M(1)
``` 

### 10.13 Compute the exterior of a binary tree

The exterior of a binary tree is the following sequence of nodes: the nodes from the root to the leftmost leaf, followed by the leaves in left-to-right order, followed by the nodes from the rightmost leaf to the root. For example, the exterior of the below tree is <A, B, C, D, E, H, M, N, P, O, I>

```
                                                      A (0)
                                               /                \
                                         B(0)                     I(1)
                                      /       \                /       \
                                     C(0)      F(1)          J(0)       O(0)
                                   /   \          \            \          \
                                  D(0)  E(1)       G(1)        K(0)       P(0)
                                                  /           /   \
                                                 H(0)       L(1)  N(0)
                                                             \
                                                             M(1)
``` 


### 10.14 Compute the right sibling tree
Assume that a binary tree node has a next field that holds a binary tree node (distinct from the left and right children). This field will be used to compute a map from nodes to their right siblings. The input is assumed to perfect binary tree. Write a program that takes a perfect binary tree, and sets each node's next field to the node on its right, if one exists.

```
                 A
            /        \
           B ----------I
         /   \       /  \
        C---- F-----J----M
       / \   / \   / \  / \
      D---E-G---H--K--L-N--O    
```

### 10.15 Implement locking in a binary tree
A node's state cannot be set to lock if any of the descendants or ancestors are in lock. Changing the node's state to lock does not change the state of any other nodes. For e.g. all leaves may simultaneously be in state lock. (If this is the case, no nonleaf nodes can be in state lock.)

Write the following methods for a binary tree node class:
 * A function to test if the node is locked.
 * A function to lock the node. If this node cannot be locked, return false, otherwise lock it and return true.
 * A function to unlock the node.

Assume that each node has a parent field.

***
# Heaps
### 11.0 Implement max-heap

### 11.1 Merge sorted files

### 11.2 Sort an Increasing-Decreasing Array

### 11.3 Sort an almost sorted Array

### 11.4 Compute the K-closest stars

### 11.5 Compute the median of online data

### 11.6 Compute the K-largest elements in a max-heap

### 11.7 Implement a stack API using heap

***
# Searching

### 12.1 Search a sorted array for first occurrence of k
### 12.2 Search for a sorted array for the first element greater than k.
### 12.3 Search a sorted array for entry equal to its index.
### 12.4 Search a cyclically sorted array.
### 12.5 Compute the integer square root.
### 12.6 Compute the real square root.
### 12.7 Search in a 2D sorted array.
### 12.8 Find the mix and max simultaneously.
### 12.9 Find the kth Largest element.
### 12.10 Find the duplicate and missing element.