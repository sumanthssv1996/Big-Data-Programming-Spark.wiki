# Date:10-28-2019

# Class ID:22

## Aim: To read the data set and perform Queries on the data-set in spark.

## Input Data-set:
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP3/Doc/i.JPG)

## Procedure:
## Part1:
### * Import the data set into the spark and create the data frames by using the following command.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP3/Doc/11.JPG)

### * Save the data in the folder called output.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP3/Doc/12.JPG)

### * The screenshot of the output.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP3/Doc/13.JPG)

### * We use the following command to perform union operation.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP3/Doc/14.JPG)

### * We create 2 data-sets df1 and df2 and perform the union operation on them.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP3/Doc/15.JPG)

### * We will order them by country.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP3/Doc/16.JPG)

### * We will check for duplicate entries using the following command.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP3/Doc/17.JPG)

### * We are checking for the entries which have been repeated more than once and removing them.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP3/Doc/18.JPG)

### * We are using the group by command on the treatment field.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP3/Doc/19.JPG)

### * we are getting the result based on treatment.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP3/Doc/110.JPG)

## Part2:
### * We are using the Maximum command on the age to find the maximum age from data-set.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP3/Doc/21.JPG)

### * The above command gives us the maximum age
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP3/Doc/22.JPG)

### * We are using the Average command on the age to find the average age from data-set.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP3/Doc/23.JPG)

### * The above command gives us the average age
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP3/Doc/24.JPG)

### * We are doing a Join operation.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP3/Doc/25.JPG)

### * We are creating two data sets namely df3 and df4 and naming them left and right, the join operation is performed on the timestamp field from left and right data-sets.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP3/Doc/26.JPG)

### * The following command is for getting the 13th row in data set
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP3/Doc/27.JPG)
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP3/Doc/28.JPG)

## Bonus:
### * We will create a data frame by splitting them from commas using the parse-line function.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP3/Doc/b1.JPG)
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP3/Doc/b2.JPG)