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

Solution: [Typescript] [go]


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
Solution: [Typescript] [go]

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
Solution: [Typescript] [go]

### 10.4 Compute the Lowest Common ancestor when nodes have parent pointers
Given two nodes in a binary tree, design an algorithm that computes their LCA. Assume that each node has a parent pointer.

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

# Heaps

# Searching