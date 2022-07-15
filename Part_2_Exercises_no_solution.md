#### Coding task for KHP students: 

File without solution 



**Task 1:** Create a 12 by 12 matrix called A with random numbers from 0 to 100 . Select the size 

```R

```



Copy here your matrix : 

```R












```



**Task 2**:  If you create second a 12 by 12 matrix called B with random numbers from 0 to 100.

Select a  size that is equal or larger than 144 what can you observe? 

```R

```



```R














```





**Task 3**:  Define the column and row using months and letters and view the matrix again

```R



```



copy here the first 3 rows and columns of A and B 

```R



```



```R














```



**Task 4**:  Define the column and row using months and letters. extract the first 5 rows and 3 columns



```R



```



```R











```



**Task 5**: Using the `library(reshape2)` use the function `melt` on the matrix and call the new object longData. What is the class of the new object? 



```R
# install.packages("reshape2")
library(reshape2)








```



**Task 6** :   run the following plot and copy the image obtained. 

```R
# install.packages("ggplot2")
library(ggplot2)



```





PLOT: 



























**Task 7**:  Convert your matrix as dataframe - use the tight command to check the class before and after

```R






```



Transform the row.names as column using the following code: 

`B.dataframe$months <- rownames(B.dataframe) ` 

where B.dataframe is the name of your dataframe. View it with head

```R





```



**Task 8** For the variables`f` you can plot the single values as follow:

```R
ggplot(B.dataframe, aes(rownames(B.dataframe), f)) + geom_point()

```



What is the month with the highest value? 

```

```



Copy the plot you have obtained here: 



















**Task 9**: If we want to see the average and the error bars for all letters we can run the following code: 



```R
ggplot(stack(B.dataframe), aes(x = ind, y = values)) +
geom_boxplot()
```



From your dataframe which letter has the highest average?  



```

```



Copy the plot below: 

























**Bonus**: try and add `+geom_jitter(alpha = 0.5)` to the previous code. Copy the plot . What is the difference? 









