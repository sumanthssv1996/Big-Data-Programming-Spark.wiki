# Date: 11-11-2019

# Class Id: 22

## Aim: Graph Frames and GraphX

## Procedure:
### * Data-set:
### We are using 3 data sets to build the graphs they are
### 1. Consumer Complaints
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP5/Doc/1.JPG)
### 2. 201508_Trip Data
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP5/Doc/2.JPG)
### 3. 201508_Station Data
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP5/Doc/3.JPG)
### * Importing the Data:
### We are going to import the data using the following commands and display their schema.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP5/Doc/4.JPG)
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP5/Doc/5.JPG)
### * Concatenation of chunks:
### We are going to create a Graph Frame By concatenation of Data
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP5/Doc/6.JPG)
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP5/Doc/7.JPG)
### * Removal of Duplicate Values:
### We use the distinct command to remove duplicate values while displaying the dataframes
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP5/Doc/8.JPG)
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP5/Doc/9.JPG)
### * Name Columns:
### We can give the existing columns new names by this command
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP5/Doc/10.JPG)
### * DataFrames Output:
### By creating new Dataframes we can perform some operations on them
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP5/Doc/11.JPG)
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP5/Doc/12.JPG)
### * Creating some vertices and edges and displaying them:
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP5/Doc/13.JPG)
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP5/Doc/14.JPG)
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP5/Doc/15.JPG)
### * Indegrees and Outdegrees in a graph:
### By this we are going to show the In and out degrees of a graph
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP5/Doc/16.JPG)
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP5/Doc/17.JPG)
### * Motif findings:
### Motifs are sub-graphs that repeat themselves in a specific network or even among various networks. Each of these Motifs, defined by a particular pattern of interactions between vertices.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP5/Doc/18.JPG)
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP5/Doc/19.JPG)

## Bonus:
### * Vertex Degree:
### We can find the vertex degrees by the following command
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP5/Doc/b0.JPG)
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP5/Doc/b1.JPG)
### * Most common destination:
### We can solve this by grouping them by count.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP5/Doc/b2.JPG)
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP5/Doc/b3.JPG)
### * Highest ratio between In degree and fewest out degrees
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP5/Doc/b4.JPG)
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP5/Doc/b5.JPG)
### * Saving the graphs to a new generated file
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP5/Doc/b6.JPG)
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP5/Doc/b7.JPG)
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP5/Doc/b8.JPG)