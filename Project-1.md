# Project 1 #

## Creating a Semi-formal Expression Evaluator in C ##

### Steps ###
1. Convert expression from infix to postfix representation
2. Create a binary (expression) tree from the postfix representation of the input.
3. Compute the value for the expression by means of an adequate tree traversal.

### Assumptions ###
1. Any nonegative integer is a valid infix expression
2. If a and b are valid infix expressions, then (a+b), (a-b),(a*b), and (a/b) are valid infix expressions.
3. The inly valid infix expressions are those defined by assumptions 1 and 2.

## My Approach ##
 Considering that an expression tree takes the form: ![Binary Expression Tree](https://cdncontribute.geeksforgeeks.org/wp-content/uploads/expression-tree.png)
Then the root node of the tree will contain the operator while it's children are the operands. This can also help with ordering. 

### Project Structure ###
A binary tree needs to be constructed for the assignment. This means that there's going to have to be a Node struct and struct pointers to contain the data structure. 

The structs, themselves, should have 4 properties:
* data (will either be an operand or operator)
* parent (pointer to parent node)
* leftChild (pointer to left child)
* rightChild (pointer to right child)
 

