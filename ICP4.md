# Date: 11-05-2019

# Class ID: 22

## Aim: Spark Streaming

## Procedure:

## Part-1:
### * In this part we are going to generate some log files and execute the word count program for the log files we have generated. We use a simple python code for generating the log files.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP4/Doc/1.JPG)
### * We are generating 30 log files with equal amount of text and the time interval 5.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP4/Doc/2.JPG)
### * The second program takes the log files and generates the word count.
### * They both must be executed simultaneously so the log files which are generated dynamically are taken for the word count.
### * Generating log files.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP4/Doc/3.JPG)
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP4/Doc/4.JPG)
### * Sample of log files.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP4/Doc/5.JPG)
### * word count output from log files.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP4/Doc/6.JPG)

## Part-2:
### * We are performing word count from the sever port. We are connecting to the server port and we start listening the data. As soon as we receive the data then word count is performed on it.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP4/Doc/7.JPG)
### * We are sepecifying the time interval as 5 seconds.
### * After the data is received from the port, the data is mapped.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP4/Doc/8.JPG)
### * We are using netcat to connect to the port.
### * And we are sending data through the port.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP4/Doc/9.JPG)
### * The data received is taken and mapped and we get the output.

## Bonus:
### * In the bonus we are writing a program to count the character frequency in a word. The words with the same character count are given as a output.
### * This code is written in python.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP4/Doc/10.JPG)
### * We are specifying to listen to the port for every 5 seconds to check for new data.
### * After receiving new data, the data is mapped.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP4/Doc/11.JPG)
### * Data is sent through the port by using netcat in Command Prompt.
![](https://github.com/sumanthssv1996/Big-Data-Programming-Spark/blob/master/ICP4/Doc/12.JPG)
### * We get the final output.