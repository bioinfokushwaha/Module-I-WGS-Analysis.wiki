* Data Visualization
* Purpose : To understand data and explore hidden pattern
*  Requirement: data :(variable, vector, matrix, Df,List)
* Possibility 1: Create dataset 
*              2: Use built-in dataset
*              3: import dataset
* use plot function plot ()
  plot(1)
  plot(1:10)
  ?plot

### how to create data points for emprical research
    v1<-1:10;v1  
    v2<-seq(2,30,3);v2

    plot(1:10,seq(2,30,3))
    plot(v1,v2)

### Data point type: line
    plot(v1,v2,type = "l")
    plot(v1,v2,type = "l",main="PhD Course work",xlab = "Student",ylab="Marks")
    rm(list=ls())

#### Generation of hypothesis modelling testing and analysis
#### Assumption: 1: All the students are equally good
####             2: Majority is good
####	       3: Majority is not good
####
#### Function  : runif():data-points from a uniform distribution
####           : rnorm():data-points from a normal distribution.
#### 	     : dlnorm(): lognormal  distribution for high-end tailed data

            set.seed(100) #  for uniform initialize of pseudorandom number generator.

            v1<-1:20; v1    # Generated data for student count 

#### uniform distribution:
#syntax: runif(number,low, high,)/runif(number,min=0, max=1)
    v2<-runif(20,0,1);v2 	 # To generate class Attendence 
    plot(v1,v2,type = "l",main="R-Course",xlab = "Student",ylab="Performance",
     col="red")
