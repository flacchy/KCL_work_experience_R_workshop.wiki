#### Coding task for KHP students: 

File with solution 



**Task 1:** Create a 12 by 12 matrix called A with random numbers from 0 to 100 . Select the size 

```R
A <- matrix(sample(0:100,size = 144,replace=TRUE), ncol = 12, nrow = 12)
summary(A)
dim(A)
A
```



Copy here your matrix : 

```R
> A
      [,1] [,2] [,3] [,4] [,5] [,6] [,7] [,8] [,9] [,10] [,11] [,12]
 [1,]   79   56   14   36   77   45   70   29   21    95    18    92
 [2,]   28   17   75   89   57   92   44   88   90     2    24    54
 [3,]   13   76   47   75   19   72   20   21   59    26    70    80
 [4,]   85    0   94   44   94   17   60   43   87     7    40    12
 [5,]   31    9    9    1   77   95   15    7   64    93    67    98
 [6,]    1   69   33    0   20   19   48   30   66     5    20     2
 [7,]    3   20   68   13    1   41   73    7   41    35    60     3
 [8,]   40   80   55   33   50   94   51   20   32    72    67    43
 [9,]   35   18   50   85   30   50    4   94    2    76    76    41
[10,]   41   83   81   68   97   89   95   48   35    97    42   100
[11,]   20   56   69   41   69   46   30   46   62     3    95    27
[12,]   55   39   76   32   99   94   19   95   25    59    77    14
```



**Task 2**:  If you create second a 12 by 12 matrix called B with random numbers from 0 to 100.

Select a  size that is equal or larger than 144 what can you observe? 

```R
B <- matrix(sample(0:100,size = 168,replace=TRUE), ncol = 12, nrow = 12)
summary(B)
dim(B)
B
# we can observe that the numbers are not repeated in a patter, for example.
```



```R
> B
      [,1] [,2] [,3] [,4] [,5] [,6] [,7] [,8] [,9] [,10] [,11] [,12]
 [1,]   68   53   47   96   47   88   76   31   35    46    39    72
 [2,]   51   23   70   73   54   74   77   48   65    21    92    90
 [3,]   98   73   38   79   72   96   35   54   66    50    46    47
 [4,]   41   63   20   63   33   74   80   45   21    86    66    56
 [5,]   94    4   83   95   44   15   54   88   35    29    70    13
 [6,]   83    2   14    7   97   44   37   41   46    77    94     1
 [7,]   88   35   39   65   46   76   57   79   25    81    63    31
 [8,]   24   40   17   22   99   24   80   11   30    42     9    73
 [9,]   21   32   40   47   31   81   62    2   41    12    70   100
[10,]   48    2   41   96   87   26   35   13   67    53    43    12
[11,]    2   49    8    2    5   71   93   67   19    36     9    30
[12,]   69   91   85   49   31   79   60   69   41    49    41    44
```





**Task 3**:  Define the column and row using months and letters and view the matrix again

```R
dimnames(B) <- list(month.abb[1:12], letters[1:12])
B
```



copy here the first 3 rows and columns of A and B 

```R
A[1:3, 1:3]
B[1:3, 1:3]

```



```R
> A[1:3, 1:3]
[,1] [,2] [,3]
[1,] 79 56 14
[2,] 28 17 75
[3,] 13 76 47

> B
[,1] [,2] [,3]
[1,] 68 53 47
[2,] 51 23 70
[3,] 98 73  38

```



**Task 4**:  Define the column and row using months and letters. extract the first 5 rows and 3 columns

```R
dimnames(B) <- list(month.abb[1:12], letters[1:12])
B[1:5, 1:3]

```



```R
> B[1:5, 1:5]
     a  b  c  d  e
Jan 68 53 47 96 47
Feb 51 23 70 73 54
Mar 98 73 38 79 72
Apr 41 63 20 63 33
May 94  4 83 95 44
```



**Task 5**: Using the `library(reshape2)` use the function `melt` on the matrix and call the new object longData. What is the class of the new object? 



```R
# install.packages("reshape2")
library(reshape2)


longData<-melt(B)
head(longData)
class(B)
class(longData)
```



**Task 6** :   run the following plot and copy the image obtained. 

```R
# install.packages("ggplot2")
library(ggplot2)

ggplot(longData, aes(x = Var2, y = Var1)) +
geom_raster(aes(fill=value))
```

![](https://github.kcl.ac.uk/k1773872/I_Heart_Research_Academy/blob/main/Session_1/Task6.png)



**Task 7**:  Convert your matrix as dataframe - use the tight command to check the class before and after

```R
class(B) # matrix
B.dataframe <- as.data.frame(B)
class(B.dataframe) # data.drame
```



Transform the row.names as column using the following code: `B.dataframe$months <- rownames(B.dataframe) ` where B.dataframe is the name of your dataframe. View it with head

```R
B.dataframe$months <- rownames(B.dataframe)
head(B.dataframe)
```





**Task 8** For the variables`f` you can plot the single values as follow:

```R
ggplot(B.dataframe, aes(rownames(B.dataframe), f)) + geom_point()
```

What is the month with the highest value? 

```

```

Copy the plot you have obtained here: 

![](https://github.kcl.ac.uk/k1773872/I_Heart_Research_Academy/blob/main/Session_1/Task8.png)



**Task 9**: If we want to see the average and the error bars for all letters we can run the following code: 



```R
B.dataframe <- as.data.frame(B)
ggplot(stack(B.dataframe), aes(x = ind, y = values)) +
geom_boxplot()
```



From your dataframe which letter has the highest average?  



```

```



Copy the plot below: 
![](https://github.kcl.ac.uk/k1773872/I_Heart_Research_Academy/blob/main/Session_1/Task9.png)




**Bonus**: try and add `+geom_jitter(alpha = 0.5)` to the previous code. Copy the plot . What is the difference? 

```R
ggplot(stack(B.dataframe), aes(x = ind, y = values)) +
  geom_boxplot()+geom_jitter(alpha = 0.5)

```

![](https://github.kcl.ac.uk/k1773872/I_Heart_Research_Academy/blob/main/Session_1/Bonus_track.png)




