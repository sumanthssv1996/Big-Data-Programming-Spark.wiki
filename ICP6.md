# Date: 11-18-2019

# Class Id:22

## Aim: Distributed Collection of Data using Graph Frames and GraphX Algorithms.

## Procedure:
## * Importing data And Giving out the schema.
### We are using 3 data-sets. We are going to import them and display their schema.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP6/Doc/1.JPG)
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP6/Doc/2.JPG)
### We are going to perform some operations on them.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP6/Doc/3.JPG)
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP6/Doc/4.JPG)
## * Triangle count:
### Triangle counting is a community detection graph algorithm that is used to determine the number of triangles passing through each node in the graph. A triangle is a set of three nodes, where each node has a relationship to all other nodes.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP6/Doc/5.JPG)
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP6/Doc/6.JPG)
## * Shortest Path:
### We are finding shortest path with respect to stations.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP6/Doc/7.JPG)
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP6/Doc/8.JPG)
## * Page Rank:
### PageRank is an algorithm that measures the transitive influence or connectivity of nodes. It can be computed by either iteratively distributing one node’s rank (originally based on degree) over its neighbors or by randomly traversing the graph and counting the frequency of hitting each node during these walks.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP6/Doc/9.JPG)
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP6/Doc/10.JPG)
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP6/Doc/11.JPG)
## * Saving the Graphs:
### We use the following command for saving the graphs.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP6/Doc/12.JPG)
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP6/Doc/13.JPG)

## Bonus:
## 1. Label Propagation Algorithm:
### The Label Propagation algorithm (LPA) is a fast algorithm for finding communities in a graph. It detects these communities using network structure alone as its guide and doesn’t require a predefined objective function or prior information about the communities.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP6/Doc/b1.JPG)
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP6/Doc/b2.JPG)
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP6/Doc/b3.JPG)
## 2. Breadth First Search:
### Breadth First Traversal (or Search) for a graph is similar to Breadth First Traversal of a tree (See method 2 of this post). The only catch here is, unlike trees, graphs may contain cycles, so we may come to the same node again. To avoid processing a node more than once, we use a boolean visited array.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP6/Doc/b4.JPG)
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP6/Doc/b5.JPG)