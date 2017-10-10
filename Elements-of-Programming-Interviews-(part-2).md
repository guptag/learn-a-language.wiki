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



# Heaps

# Searching