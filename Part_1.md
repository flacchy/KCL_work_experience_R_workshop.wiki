### Introduction

The idea for this small tutorial session is for you to see how to use `R` and `Rstudio`. Information in this document will cover:

- the basic use of R

- some statistical analyses

- how to graphically visualise the data

Bioinformatics analyses require skills that include extensive database management, query and analysing these data and this is why learning to code is a key skill in this field , and this includes coding in R.

R is a freely distributed and widely used programing language and environment for statistical computing, data analysis and graphics. It is open source , widely-used and powerful programming language.

This will be a short introduction to R and coding 

<br/><br/>
------------------
### Sections: 

- [Installation]()
- [Packages]()
- [Coding]()

<br/><br/>
--------------------------------
#### Installation: 

Online options: 

We will be using Rcloud https://rstudio.cloud/plans/free Ask them to register to the free version

I have created a project: 

<br/><br/>
--------------
#### Packages :

Fundamental units of reproducible R code.

They include reusable R functions and information on how to use them (sometimes they contain sample data to test them) and are also known as libraries.

There are different ways to install packages based on the repository that held them. For example `Bioconductor` (https://www.bioconductor.org/) : is an open source community that specifically develops R Bioinformatics tools for the analysis of high-throughput genomic data.

Note of caution: multiple packages can do the same thing; this is quite common in the open source world. Some will do it better, some less, some will work better with a type of data or have a specific function you want.

`RStudio` is an integrated development environment (IDE) for R. It includes a console, syntax-highlighting editor that supports direct code execution, as well as tools for plotting, history, debugging and workspace management.

<br/><br/>
-----------------------------------
#### Let's start coding 

##### R studio: 
As you open R studio you will see various panels: 
- top left panel: the Source, a notepad for your code. This can be in the form of notebooks/ markdowns etc. It is there are where you can write your code and save it as a document (`.R`, `.Rmd` etc ) for future use 

-  bottom left panel: the Console window. This  is the standard R console window (the only one you would see if you used only R and not R via RStudio. This is the window where you type in commands and the results are returned.

- top right panel: the Workspace / History. Here we will see all the objects that we have created in the current R session (Environment tab) and the commands you have used in the current R session (History tab).

- bottom right you can see Files / Plots / Packages / Help.  This area is primarily used for displaying plots (graphs) and for using the help system.

<br/><br/>
--------------------------------
##### R coding 

**R** is a command driven program, which means that you type in code to the Console window and it returns the result

```R
5+6
7+8
(25*5)/10
```


You can  type the  code directly into the Console window or you can type it into a text file, and then run the code you have written in the Console window. By saving the commands in a file we can generate scripts that can be stored and used multiple times. Remember that you will have to be saved them as `.R`

               File -> New File -> R Script



**Let's have a look at some information**

The hash key `#` represent a comment. So anything after will be ignore by the terminal. These are mainly for us to remember what we did and are quite handy when we provide the code to other people. 

```R
# Before we start let's check the version: 
sessionInfo()

# Check where we are 
getwd()
```


##### Data structure

The basic data structure in R  is the **vector**  and it come in two form: 

- **atomic vectors** : all elements of an atomic vector must be the same type

- **lists**: the elements of a list can have different types.



```R
#Vectors: 
x <- 6*3
x
y <- c(10, 9, 8, 7, 6, 5, 4, 3, 2, 1) # c short for concatenate 
y
z <- seq(from = 10, to = 1, by = -1) # seq = sequence 
z
```



```R
#List: 
# we can use the 3 vectors we have generated to create a list 
my_list1 <- list(x,y,z)
my_list1 
# Note that Indexing in R starts at 1, not 0.
```



To look at the variables  available in the current environment: 

```R
ls() #list the variables in a program.
```


We can also remove a variable from the command line and check. This will appear in the environment tab of Rstudio. 

```R
rm("x")
ls()
```

##### Functions

`ls`, `rm`  are pre-built and ready to use  **functions**. Functions allow you to automate common tasks in a more powerful and general way than copy-and-pasting. 

Other  'functions'  that are already defined and are part of the *base package* are: 

```R
sqrt(25) #square root 
min(y) 
max(y)
mean(y)
```


We can access information on function as follow: 

```R
help(sqrt) # or ?sqrt
```

To the elements of the function as follow: 

```R
sqrt # without parenthesis 
```


<br/><br/>
--------------------------------------------------------
##### Data types

R  base data structures can have one or  two  dimensions (there is a another type but we are not going to see it here) and base on the content we can separate them as: 

- homogeneous:  all contents must be of the same type 

  - atomic vector (1 dimension )

  - Matrix (2 dimensions)

    

- Heterogeneous : different types data type

  - List  (1 dimension )
  - data frames (2 dimension )

Note that the basic data types in R are:  double, integer, complex, logical, and character.

```R
y <- c(10, 9, 8.5, 7, 6.4, 5.1, 4, 3, 2, 1)
class(y)
grades <- c("A",  "B", "C", "D", "F" )
class(grades)
exams_performed <- c(TRUE, TRUE, FALSE, TRUE, FALSE)
class(exams_performed)
```



If you have a logical vector this can be converted into numerical. This can be useful if you want to sum values

```R
exams.numeric <- as.numeric(exams_performed)
class(exams.numeric)
exams.numeric
```



**Create a new list:** 
Lists are different from atomic vectors because their elements can be of any type, including list

```R
mylist <- list(1:5,  c("A",  "B", "C", "D", "F" ), c(10, 9, 8.5, 7, 6.4, 5.1, 4, 3, 2, 1))
mylist
class(mylist)
str(mylist)
mylist[[2]] #you can access Access individual values by location using [] 
```


<br/><br/>
--------------------------------------------------------
##### Matrix

Collection of data sets of one type, organised in two dimensions.  It has a fixed number of rows and columns. 

```R
A <- matrix(sample(0:100,36,replace=TRUE), ncol = 6)
# "sample" takes a sample of the specified size from the elements of x using either with or without replacement.
# sample(x, size, replace = FALSE, prob = NULL) where x = range of numers we want A

summary(A) # print a summary of the matrix 
head(A)  # to view the first elements (the head == beginning )
```



Assign rownames and columnames 

```R
# Define the column and row names
dimnames(A) <- list(month.abb[1:6], letters[1:6])
head(A) # we have added the names to columns and row - still a matrix
```


<br/><br/>
--------------------------------------------------------
##### Dataframe

Data frames can be compared to table in excel sheets. 

- Used for storing data tables. 

- Can contain multiple data types in multiple columns. These are called fields.

- It has column and row names. The row names has to be **unique and cannot contain empty columns**; whilst you can have empty values in columns

  

Let's transform our matrix it into a dataframe: 

```R
A.data.frame <- as.data.frame(A)
class(A.data.frame)
A.data.frame
```

**Packages intallation:**
```r
install.packages("ggplot2")
install.packages("reshape2")
```

**Loading packages:**

```r
library(ggplot2)
library(reshape2) 
```




