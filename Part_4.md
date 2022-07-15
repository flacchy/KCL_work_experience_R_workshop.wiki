
#### Dataset for the project: 
The dataset used for these analyses is publicly available as part of the peer review pubblication: "Replication and Refinement of a Vaginal Microbial Signature of Preterm Birth in Two Racially Distinct Cohorts of U.S. Women".

Webpage for the pubblication: https://www.pnas.org/doi/10.1073/pnas.1705899114#executive-summary-abstract 

The dataset will be provided with this document, so that you can run them yourself

Metadata file is available [here](https://github.com/flacchy/KCL_work_experience_R_workshop/blob/main/Materials/BJC_sample_data_lessCol_N100.csv)

Note: Make sure you create a folder in your Desktop and call it `KHP` inside copy the files provided. 

#### Setup 

This is an important step. We need to make sure we know the location of the files and change the path accordingly. For example
1. Create a directory (folder) in the Desktop of your computer and call it 'KHP' 
2. Save all the file provided in the folder 'KHP'

In the chunks of code [ grey boxes in this wiki] the `#` key is a comment. So it will be ignore by the program. 

```{r }
getwd() # This command tell you in which folder you are
#setwd() 
```

We need to upload packages/libraries that will allow us to perform the analyses. There are different packages available (and you can also make your own). 

**R packages:** - Functions in R are in general part of a package, such as the base package for sqrt - Only the standard packages are loaded when you start R: base, graphics, stats, utils - Other packages are loaded by the library command

Remember that a package need to be installed before is loaded. 

The first time we want to use a 'non-standard' package we will have to install it. 
The first time you run this command it will take a bit of time 



<br><br>

```r
# install.packages( "ggplot2", "dplyr",  "tidyr" , "ggpubr", "data.table") 
```


-------------------------------------------
#### Coding 

##### 1. Upload the dataset 
Before exploring the dataset we need to import it into R.

```{r}
metadata <- read.csv("BJC_sample_data_lessCol_N100.csv", header = T, row.names = 1)
dim(metadata)
colnames(metadata)
summary(metadata)
rownames(metadata) <- metadata$SampleID
```

##### 2. Explore the dataset 

A way to explore the dataset is to create a table which can allow us to see how many samples belong to the Term group and how many the Preterm group: 

```{r}
table(metadata$Outcome)
table(metadata$Race)
```

##### 3. Plot: 
Now we can run our first plot and save it. The plot will be saved in the current working directory (this means it will be saved in the folder you are currently working on). You can check what is the `getwd()` command in the console. 

```{r, echo=FALSE, message=FALSE}
ggplot(metadata, aes(x=Race, fill=DeliveryMode))+
  geom_bar(position = "dodge")+
  geom_text(aes(label=..count..), stat='count', 
            position = position_dodge(0.9), vjust=-0.2)+
  labs(x = "Ethnicity", y = "Count", fill = "Delivery")+
  ggtitle("Demographic information")+
  theme_bw()

ggsave("Demographic_by_deliverymode_splitEthnicity.png")
```

<img src="https://github.com/flacchy/KCL_work_experience_R_workshop/blob/main/Materials/Demographic_by_deliverymode_splitEthnicity.png" width="50%" height="50%">


Homework: How can you look at the Outcome? 

```{r}
# Plot as above but replace Deliverymode with Outcome

```



**3a. Scatterplot:**
Let's create a different type of plot: a **scatterplot**. 

A scatter plot uses dots to represent values for two different *numeric* variables. 

Note:  If you are using a markdown you can open the box below the chunk to switch between the information and the plot: 

```{r, echo=FALSE, message=FALSE}
# Explore some variables 
metadata$BirthWeightKg <- as.numeric(metadata$BirthWeightKg)
typeof(metadata$BirthWeightKg)

min(na.omit(metadata$BirthWeightKg))
max(na.omit(metadata$BirthWeightKg))
min(na.omit(metadata$BirthLengthCm))
max(na.omit(metadata$BirthLengthCm))
```

```{r, echo=FALSE, message=FALSE}
# run the plot: 
metadata %>%  drop_na(BirthWeightKg) %>% 
  drop_na(BirthLengthCm) %>%
  filter(BirthWeightKg > 0.01) %>% 
  ggplot( aes(x=BirthLengthCm, y=BirthWeightKg, color= Outcome)) + 
  geom_point()
ggsave("Scatterplot_birthweight_birthLength.png")
```

<img src="https://github.com/flacchy/KCL_work_experience_R_workshop/blob/main/Materials/Scatterplot_birthweight_birthLength.png" width="50%" height="50%">

*Homework:*  add the labs to the plot. Try and change the text 

Can you colour by a different variable? 

`labs(y="Weight at birth in Kg", x="Length at birth in cm ", subtitle="Scatter plot")`


```{r}
# re run the plot above adding  labs tp the plot above 

# labs(y="Weight at birth in Kg", x="Length at birth in cm ", subtitle="Scatter plot")



```


*3b. Boxplot:*

Another type of plot is a boxplot. And can be useful to understant what is happening with the data as we can look at the spread and skewness groups of numerical data through their quartiles (the data points are divided into four parts, or quarters, of more-or-less equal size). The second quartile is the median (50% of the data lies below this point). 
- Q0 = Minimum. Lowest data point [excluding any outliers]
- Q1: Lower quartile [25th percentile]. Median of the lower half of the dataset.
- Q2 = Median. Middle value
- Q3: Upper quartile [75th percentile]. Median of the upper half of the dataset
- Q4 = Maximum. Highest data point [excluding any outliers]. 

As we have missing values for 
```{r, echo=FALSE, message=FALSE}
metadata %>%  drop_na(BMI) %>% 
  ggplot(aes(x=Outcome, y=BMI)) + 
  geom_boxplot(outlier.colour="black", outlier.shape=8,
               outlier.size=2)+
  ggtitle("Boxplot Outcome - BMI")
ggsave("BoxPlot_outcome_bmi.png")
```

<img src= "https://github.com/flacchy/KCL_work_experience_R_workshop/blob/main/Materials/BoxPlot_outcome_bmi.png" width="50%" height="50%">

We can run the same boxplot to explore BMI and other variables: 

```{r, echo=FALSE, message=FALSE}
metadata %>%  drop_na(BMI) %>% 
  ggplot(aes(x=Race, y=BMI)) + 
  geom_boxplot(outlier.colour="black", outlier.shape=8,
               outlier.size=2)+
  labs(x="Ethnicity", y= "Body Mass Index (BMI)")+
  ggtitle("Boxplot Ethnicity - BMI")
ggsave("BoxPlot_eth_bmi.png")
```

<img src="https://github.com/flacchy/KCL_work_experience_R_workshop/blob/main/Materials/BoxPlot_eth_bmi.png" width="50%" height="50%">


We can also run the same plot and colour it with another variable. This is part of the data exploration, to understand the samples provided.

```{r, message=FALSE, echo=FALSE}
metadata %>%  drop_na(BMI) %>% 
  ggplot(aes(x=Race, y=BMI, color=Outcome)) + 
  geom_boxplot(outlier.colour="black", outlier.shape=8,
               outlier.size=2)+
  labs(x="Ethnicity", y= "Body Mass Index (BMI)", colour="Pregnanacy outcome")+
  ggtitle("Boxplot")
ggsave("BoxPlot_ETH_outcome_bmi.png")
```

<img src="https://github.com/flacchy/KCL_work_experience_R_workshop/blob/main/Materials/BoxPlot_ETH_outcome_bmi.png" width="50%" height="50%">


*3c. Add statistical test to the plot* 
We can also run statistical tests and automatically add them to the plot:  

```{r, message=FALSE, echo=FALSE}
metadata %>%  drop_na(BMI) %>% 
  ggplot(aes(x=Race, y=BMI)) + 
  geom_boxplot(outlier.colour="black", outlier.shape=8,
               outlier.size=2)+
  labs(x="Ethnicity", y= "Body Mass Index (BMI)")+
  ggtitle("Boxplot Ethnicity - BMI")+
  stat_compare_means(label = "p.format") 
ggsave("BoxPlot_eth_bmi_withStats.png")
```

<img src="https://github.com/flacchy/KCL_work_experience_R_workshop/blob/main/Materials/BoxPlot_eth_bmi_withStats.png" width="50%" height="50%">

We have so far explore what we call 'Metadata'. This are variable collected from participant to the study. 






