# Date:10-14-2019

# Class Id:22

## Aim: 
### Spark program using text data as the input and program should have at least Two Spark Transformations and Two Spark Actions. We are performing two Programs

## Two Transformations:
### Map and FlatMap are the transformation operations in Spark.

## Map()
### Applies to each element of RDD and it returns the result as new RDD. In the Map, operation developer can define his own custom business logic.One to one transformation.

## FlatMap()
### In the FlatMap operation, a developer can define his own custom business logic.A FlatMap function takes one element as input process it according to custom code (specified by the developer) and returns 0 or more element at a time. flatMap() transforms an RDD of length N into another RDD of length M. One to many transformation

## Two actions:
### For each and take are two actions.

## Foreach()
### It do not return any value.It executes input function on each element of an RDD.

## Take()
### The take action returns an array of the first n elements (not ordered).

## 1. Word Count:
## Input:
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP1/DOC/11.JPG)
### We are giving some text as input
## Output:
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP1/DOC/15.JPG)
### We are getting the word count as output.
### Logic:
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP1/DOC/13.jpeg)
### The map and reduce phases of the program.
## Code:
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP1/DOC/12.JPG)
### We have used both transformations and actions of the spark.
## Execution:
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP1/DOC/14.JPG)

## 2. Secondary Sorting:
## Input:
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP1/DOC/21.JPG)
### We are giving some ordered pairs with keys to sort.
## Output:
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP1/DOC/24.JPG)
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP1/DOC/25.JPG)
### We are getting the sorted list as output.
## Code:
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP1/DOC/22.JPG)
## Execution:
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP1/DOC/23.JPG)