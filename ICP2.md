# Date: 10-21-2019

# Class ID:22

## Aim: Perform merge-sort and Depth First Search in Scala.

## Procedure:
## 1. Merge Sort:
### * Merge Sort is a Divide and Conquer algorithm. It divides input array in two halves until each and every individual element is split as an equal half , calls itself for the two halves and then merges the two sorted halves. 
### * We are going to provide the following input as an array to perform the Merge sort on it.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP2/Doc/11.JPG)
### * We are going to provide two functions to finish the job, one is the mergesort() It divides the arrays into halves and sends them for sorting in a recursive method.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP2/Doc/14.JPG)
### * And the next function merge() is used for sorting the elements in the arrays and merging 2 arrays and sorting them back.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP2/Doc/12.JPG)
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP2/Doc/13.JPG)
### * After we perform the merge sort on the given array of input we are going to get the sorted array as the output.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP2/Doc/15.JPG)

## 2. Depth First Search:
### * It is similar to Depth First Traversal. But instead of a tree we are going to perform it in graphs.
### * In order to avoid loops, We are marking the nodes after they have been visited for the first time.
### * By this we can stay away from travelling to node that has already been visited.
### * When we have reached a dead end it travels back to the previous node to check if any other nodes have been left unvisited.
### * After all the nodes are traveled we are getting the output in the order of nodes we have visited one by one.
### * We are going to give inputs of the graph in the form of lists. Each list consists the neighboring nodes.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP2/Doc/21.JPG)
### * When we enter a node we check if it is visited.If it is not visited we are going to mark it visited and check it's neighboring nodes.If we find a dead end we do back tracking.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP2/Doc/22.JPG)
### * Now we are telling to start from node 4.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP2/Doc/23.JPG)
### * This the order of the nodes we have visited.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP2/Doc/24.JPG)