# CaseStudy_2

doshanth-manideep edited this page 15 hours ago · [3 revisions](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2/_history)

- Plotting with dataset
- Purpose : To understand data and explore hidden pattern
- Requirement: data :(variable, vector, matrix, Df,List)
- Possibility

### 1: Create dataset

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#1-create-dataset)

### 2: Use built-in dataset

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#2-use-built-in-dataset)

### 3: import dataset

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#3-import-dataset)

```r
rm(list=ls()) #required packages and data
library(datasets) # Load/unload base packages manually data() ?iris datasets::iris #### To see dataset
```

### Objective of dataset creation

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#objective-of-dataset-creation)

```r
\#Question : is sepal/petal length/width can be use tp identify plant species?
```

### Outlook of iris dataset

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#outlook-of-iris-dataset)

```r
head(iris,3) # quick look of dataset class(iris) # R object class dim(iris) # dimension colnames(iris) # To know data variable row\.names(iris)
```

### comprehensive summary of variable/dataset

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#comprehensive-summary-of-variabledataset)

```r
summary(iris$Sepal.Length) ## Numerics/ quantitative summary(iris$Species) # Character/label summary(iris)
```

##### Data Plotting with PLOT()

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#data-plotting-with-plot)

```r
plot(iris$Species) # Categorical variable plot(iris$Petal.Length) # Quantitative variable
```

```r
\######### Q1: What is relation between variable #############
```

### Categorical x Quantitative

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#categorical-x-quantitative)

```r
plot(iris$Species, iris$Petal.Width,xlab="Species",ylab="Petal width", col=c("red","green","blue"))
plot(iris$Species, iris$Petal.Width,col=c("red","green","blue"))
```

### Quantitative x Quantitative : Relation between two variable

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#quantitative-x-quantitative--relation-between-two-variable)

```r
plot(iris$Petal.Length, iris$Petal.Width) plot(iris) # Entire data frame
```

### Plot with options

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#plot-with-options)

```r
plot(iris$Petal.Length, iris$Petal.Width, col = "#cc0000", # Hex code for datalab.cc red pch = 20, # Use circles for points:19,20,21,22 main = "Iris: Petal Length vs. Petal Width", xlab = "Petal Length",ylab = "Petal Width")
```

```r
plot(iris$Petal.Length, iris$Petal.Width, col = c(iris$Species), # Hex code for datalab.cc red pch = 20, # Use circles for points:19,20,21,22 main = "Iris: Petal Length vs. Petal Width", xlab = "Petal Length",ylab = "Petal Width")
```

### Scatter plot:

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#scatter-plot)

### 1: Visualization of relationship of two quatitative variable

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#1-visualization-of-relationship-of-two-quatitative-variable)

### Association between variables (eg: Linear/random/exp..)

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#association-between-variables-eg-linearrandomexp)

### Spread of data(one>--\<other)

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#spread-of-dataone--other)

### Outliers (treatment)

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#outliers-treatment)

### Correlation

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#correlation)

### Data distribution: normal distribution

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#data-distribution-normal-distribution)

```r
m<-mean(iris$Petal.Length)
m std<-sqrt(var(iris$Petal.Length))
std curve(dnorm(x,mean=m, sd=std), col="darkblue", lwd=2,add=TRUE)
```

```r
\######### Q2: What is the best parameters to identify species ############# cor(iris$Petal.Length,iris$Petal.Width)
cor(iris$Sepal.Length,iris$Sepal.Width)
plot(iris$Sepal.Length, iris$Sepal.Width) t.test(iris$Petal.Length,iris$Petal.Width) t.test(iris$Sepal.Length, iris$Sepal.Width)
```

#### correlation values for variables of dataset

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#correlation-values-for-variables-of-dataset)

```r
cor(iris) head(iris) df<-iris[,1:4]
head(df) res<-cor(df,method="pearson")
res round(res, 3)
```

### correlation and significance

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#correlation-and--significance)

```r
install.packages("Hmisc") library(Hmisc) res<-rcorr(as.matrix(df),type="spearman")
res summary(res) round(res$r,3) round(res$P,6) class(res)
```

### Correlation and P-vlaue table

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#correlation-and-p-vlaue-table)

### Functions in R

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#functions-in-r)

```r
\#1 function_name <- function(arg_1, arg_2, ...)
```

### {

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#)

### Function body

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#function-body)

### }

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#-1)

```r
\#2 Calling of function
```

```r
flattenCorrMatrix <- function(cormat, pmat) { ut <- upper.tri(cormat) ###
```
data.frame( row = rownames(cormat)[row(cormat)[ut]], column = rownames(cormat)[col(cormat)[ut]], cor =(cormat)[ut], p = pmat[ut] ) } Iris_cor_pvalue <- flattenCorrMatrix(res$r, res$P) ut <- upper.tri(res$r);ut rownames(res$r)[row(res$r)[ut]] rownames(res$r)[col(res$r)[ut]] (res$r)[ut] res$P[ut]

### Ploting

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#ploting)

```r
install.packages("corrplot") library(corrplot) corrplot(res$r, type = "upper", order = "hclust", tl.col = "black", tl.srt = 0)
```

### type=upper/lower/full

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#typeupperlowerfull)

### order: correlation reordered through correlation coefficient using "hclust" method.

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#order-correlation-reordered-through-correlation-coefficient-using-hclust-method)

### text label color: tl.col

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#text-label-color-tlcol)

### for text label string rotation: tl.srt

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#for-text-label-string-rotation-tlsrt)

```r
install.packages("PerformanceAnalytics") library(PerformanceAnalytics) chart.Correlation(df, histogram=TRUE, pch=19)
```

```r
col<- colorRampPalette(c("blue", "white", "red"))(20) heatmap(x = res$r, col = col, symm = TRUE)
```

```r
rm(list=ls()) ######### Q3: What is distribution type of my data #############
```

### How to find distribution

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#how-to-find-distribution)

```r
\#install.packages("fitdistrplus") library(fitdistrplus) normal_dist <- fitdist(iris$Petal.Length, "norm")
plot(normal_dist) gamma_dist <- fitdist(iris$Petal.Length, "gamma")
plot(gamma_dist)
```

```r
\################## Quantile-Quantile plot ##############
```

### To find the type/compare of quantile distribution variables

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#to-find-the-typecompare-of-quantile-distribution-variables)

### Graphical "goodness of fit", rather a reducing numerical summary(quantifiable)

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#graphical-goodness-of-fit-rather-a-reducing-numerical-summaryquantifiable)

```r
\################### P-P Plot ##################
```

### used to visually evaluate the skewness of a distribution.

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#used-to-visually-evaluate-the-skewness-of-a-distribution)

```r
gamma_dist <- fitdist(iris$Petal.Length, "gamma")
plot(gamma_dist)
```

### Density:

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#density)

### Represents the distribution of values in a dataset

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#represents-the-distribution-of-values-in-a-dataset)

### i.e. concentrated area

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#ie-concentrated-area)

### 1. Give good idea of shape (number of peaks)

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#1-give-good-idea-of-shape-number-of-peaks)

### single(unimodal), two(bimodal) and more(multimodal)

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#singleunimodal-twobimodal-and-moremultimodal)

### 2. summarized representation of frequencies of large data

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#2-summarized-representation-of-frequencies-of-large-data)

### 3. x-axis (data value) and y-axis (relative frequency)

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#3-x-axis-data-value-and-y-axis-relative-frequency)

### data points (150): density peak is 0.5 = frequency is 75

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#data-points-150-density-peak-is-05--frequency-is-75)

### 4. Symmetrical/Asymmetry

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#4-symmetricalasymmetry)

###### Skewness

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#skewness)

### Distortion in data distribution (direction of distortion)

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#distortion-in-data-distribution-direction-of-distortion)

### Differentiate extremes values of one end to other end

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#differentiate-extremes-values-of-one-end-to-other-end)

### 5. Skewness (no/Left/right skewed)

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#5-skewness-noleftright-skewed)

### (+ve skewness): Right side tail is longer (mean & median > mode)

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#ve-skewness-right-side-tail-is-longer-mean--median--mode)

### (-ve skewness): Left side tail is longer (mode> mean & median)

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#-ve-skewness-left-side-tail-is-longer--mode-mean--median)

### (0): no skewness: (mean=mode=median)

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#0-no-skewness-meanmodemedian)

### 0:-0.5/0-0.5 no skewness

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#0-050-05-no-skewness)

### -0.5:-1/0.5-1 moderate

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#-05-105-1-moderate)

### <-1/1>: highly skewed

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#-11-highly-skewed)

### 6. importance

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#6-importance)

### LM\:independent variable and response variable

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#lmindependent-variable-and-response-variable)

### high level of unpredictability

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#high-level-of-unpredictability)

##### Kurtosis

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#kurtosis)

### Measure outlier in distribution

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#measure-outlier-in-distribution)

### High kurtosis: heavy tails or outliers (matter of investigation)

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#high-kurtosis-heavy-tails-or-outliers-matter-of-investigation)

### Low kurtosis : tails or lack of outliers (investigate/do trimming of unwanted results

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#low-kurtosis--tails-or-lack-of-outliers-investigatedo-trimming-of-unwanted-results)

### K=3 for standard normal distribution

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#k3-for-standard-normal-distribution)

```r
\######## Q4: What are the statistical parameters #######
```

### vars,count,mean,sd,median,trimmed,mad,min,max,range,

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#varscountmeansdmediantrimmedmadminmaxrange)

### skew, kurtosis

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#skew-kurtosis)

```r
summary(gamma_dist) summary(normal_dist)
```

### Selection of model and fitness

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#selection-of-model-and-fitness)

### Loglikelihood: Higher the score better the fit of model

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#loglikelihood-higher-the-score-better-the-fit-of-model)

### Akaike information criterion (AIC): Estimator of prediction error

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#akaike-information-criterion-aic-estimator-of-prediction-error)

### Bayesian Information Criterion (BIC): reverse to Loglikelihood

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#bayesian-information-criterion-bic-reverse-to-loglikelihood)

```r
\############ Q5: For you ### install.packages("psych") library(psych) describe(iris$Petal.Length) describe(iris$Petal.Width) describe(iris) data1<-describe(iris) data1$se plot(data1$se) data1$kurtosis data1$skew
```

### CLEAN UP

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#clean-up)

### Clear packages

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#clear-packages)

```r
detach("package\:datasets", unload = TRUE)
```

### Clear plots

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#clear-plots)

```r
dev.off() # But only if there IS a plot
```

### Clear console

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#clear-console)

```r
cat("\014") # ctrl+L
```

## # BAR CHARTS

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#-bar-charts)

### Simple and good (direct)

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#simple-and-good-direct)

### Quantitative variables

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#quantitative-variables)

```r
barplot(iris$Petal.Length) # Doesn't work
```

### Need a table with frequencies for each category

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#need-a-table-with-frequencies-for-each-category)

```r
PL <- table(iris$Petal.Length) # Create table barplot(PL) # Bar chart plot(PL) # Default X-Y plot (lines)
```

### BASIC HISTOGRAMS

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#basic-histograms)

### Similar to Bar Chart (quantitative\:scale/ratio/intervel/mesaured)

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#similar-to-bar-chart-quantitativescaleratiointervelmesaured)

### Shape of data

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#shape-of-data)

### Gaps in distributions

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#gaps-in-distributions)

### Outliers

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#outliers)

### Symmetery

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#symmetery)

```r
hist(iris$Sepal.Length) hist(iris$Sepal.Width) hist(iris$Petal.Length) m<-mean(iris$Petal.Length)
m std<-sqrt(var(iris$Petal.Length))
std curve(dnorm(x,mean=m, sd=std), col="darkblue", lwd=2,add=TRUE)
```

### Graph fitting

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#graph-fitting)

### Line fitting

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#line-fitting)

```r
hist(iris$Petal.Length) myhist <- hist(iris$Petal.Length)
myhist
myhist$counts multiplier <- myhist$counts / myhist$density
multiplier mydensity <- density(iris$Petal.Length)
mydensity mydensity$y <- mydensity$y \* multiplier[1]
mydensity$y plot(myhist) lines(mydensity,col="red",lwd=4)
```

#### Fitting by GROUP

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#fitting-by-group)

### Put graphs in 3 rows and 1 column

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#put-graphs-in-3-rows-and-1-column)

```r
hist(iris$Petal.Width [iris$Species == "setosa"],xlim = c(0, 3),breaks = 9, main = "Petal Width for Setosa",xlab = "", col = "red") hist(iris$Petal.Width [iris$Species == "versicolor"],xlim = c(0, 3),breaks = 9, main = "Petal Width for Versicolor", xlab = "",col = "purple")
```

```r
par(mfrow = c(3, 1))
```

### Histograms for each species using options

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#histograms-for-each-species-using-options)

```r
hist(iris$Petal.Width [iris$Species == "setosa"],xlim = c(0, 3),breaks = 9, main = "Petal Width for Setosa",xlab = "", col = "red")
```

```r
hist(iris$Petal.Width [iris$Species == "versicolor"],xlim = c(0, 3),breaks = 9, main = "Petal Width for Versicolor", xlab = "",col = "purple")
```

```r
hist(iris$Petal.Width [iris$Species == "virginica"],xlim = c(0, 3),breaks = 9, main = "Petal Width for Virginica",xlab = "",col = "blue")
```

### Restore graphic parameter

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#restore-graphic-parameter)

```r
par(mfrow=c(1, 1)) #?par
```

### Overlaying Plot

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#overlaying-plot)

```r
hist(iris$Petal.Length) hist(iris$Petal.Length, breaks = 14, # "Suggests" 14 bins freq = FALSE, # Axis shows density, not freq. col = "thistle1", # Color for histogram main = paste("Petal length"), xlab = "Petal Length") curve(dnorm(x, mean = mean(iris$Petal.Length), sd = sd(iris$Petal.Length)), col = "red", # Color of curve lwd = 2, # Line width of 2 pixels add = TRUE) # Superimpose on previous graph
```

### Add two kernel density estimators

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#add-two-kernel-density-estimators)

```r
lines(density(iris$Petal.Length), col = "blue", lwd = 2) lines(density(iris$Petal.Length, adjust = 1), col = "green", lwd = 2) ?density
```

### Add a rug plot

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#add-a-rug-plot)

```r
rug(iris$Petal.Length, lwd = 2, col = "gray")
```

```r
\######################## 3. Data Import in R ######################## getwd()
dir() #setwd("")
```

### 1. Importing data from XL

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#1-importing-data-from-xl)

```r
\#install.packages(readxl) #library(xlsx) rm(list=ls()) library(readxl) #?read_xlsx() #read_xlsx(path, sheet = NULL, range = NULL, col_names = TRUE,
```

### col_types = NULL, na = "", trim_ws = TRUE, skip = 0,

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#col_types--null-na---trim_ws--true-skip--0)

### n_max = Inf, guess_max = min(1000, n_max),progress = readxl_progress(), .name_repair = "unique")

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#n_max--inf-guess_max--min1000-n_maxprogress--readxl_progress-name_repair--unique)

```r
Sheet1 <- read_xlsx("Annotation.xlsx", sheet = 1, range= NULL, col_names = TRUE)
```

```r
Sheet2 <- read_xlsx("Annotation.xlsx", sheet = 2, range= NULL, col_names = TRUE)
```

### 2. Tab delimited file

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#2-tab-delimited-file)

```r
seqdata <- read.delim(file="Anno_exp.txt",header = TRUE, sep = "\t", stringsAsFactors = FALSE)
head(seqdata,3)
```

### 3. CSV

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#3-csv)

```r
seqdata1 <- read.csv(file="Anno.csv.csv",header = TRUE, sep = ",", stringsAsFactors = FALSE)
head(seqdata1,3)
```

```r
\################## All in one ############# install.packages("rio") library(rio) xl<-import("Annotation.xlsx", sheet=4)
head(xl) Tab<-import("Anno_exp.txt")
head(Tab,3) Csv<-import("Anno.csv.csv")
head(Csv,3)
```

##### Task-1: Merge data

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#task-1-merge-data)

```r
\#install.packages("dplyr") library(dplyr) rm(list=ls()) # To delete all variables of workspace getwd() # To know working dir
```

```r
dir() # To see files at WD
```

### For the merging of two datasets, we need common ids

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#for-the-merging-of-two-datasets-we-need-common-ids)

### left_join (join as per left DF )

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#left_join-join-as-per-left-df-)

### right_join (join as per right DF)

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#right_join-join-as-per-right-df)

### inner_join (join as per common)

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#inner_join-join-as-per-common)

### full_join (join the both dataset as Unioin)

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#full_join--join-the-both-dataset-as-unioin)

```r
DF<-import("Annotation.xlsx", sheet=5)
head(DF) DF2<-import("Annotation.xlsx", sheet=6)
head(DF2)
```

### Data1 Data2 Merged_Data

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#data1-----------data2-----------------merged_data)

### ID cnt ID cnt ID cnt1 cnt2

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#id-cnt--------id----cnt---------------id-cnt1-cnt2)

### A 3 A 2 A 3 2

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#a--3----------a-----2-----------------a---3---2)

### B 13 B 22 --> B 13 22

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#b--13---------b-----22---------------b---13--22)

### C 23 C 12 C 23 12

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#c--23---------c-----12----------------c---23--12)

### D 37 D 32 D 37 32

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#d--37---------d-----32----------------d---37--32)

### F 3 E 2 F 3 NA

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#f--3----------e-----2-----------------f---3---na)

```r
\#1. Merge type: left_join Left_join<- left_join(DF, DF2, by ='ID')
Left_join Left_join1<- left_join(DF2, DF, by ='ID')
Left_join1
```

```r
\#2. Merge type: right_join Right_join<- right_join(DF, DF2, by ='ID')
Right_join Right_join1<- right_join(DF2, DF, by ='ID')
Right_join1
```

```r
\#3. Merge type: inner_join Inner_join<- inner_join(DF, DF2, by ='ID')
Inner_join
```

```r
\#4. Merge type: full_join Full_join<- full_join(DF, DF2, by ='ID')
Full_join
```

### Common Bioinformatics example

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#common-bioinformatics-example)

```r
Exp<-read_xlsx("Annotation.xlsx", sheet = 7, range= NULL, col_names = TRUE)
head(Exp) Annotation<-read_xlsx("Annotation.xlsx", sheet = 8, range= NULL, col_names = TRUE)
head(Annotation)
```

```r
\#1. Merge type: left_join Left_join_Bi<- left_join(Annotation, Exp, by ='ID')
```

```r
\#2. Merge type: right_join Right_join_Bi<- right_join(Annotation, Exp, by ='ID')
```

```r
\#3. Merge type: inner_join Inner_join_Bi<- inner_join(Annotation, Exp, by ='ID')
```

```r
\#4. Merge type: full_join Full_join_Bi<- full_join(Annotation, Exp, by ='ID')
```

```r
NCBI_blastn <- read_xlsx("../Annotation.xlsx", sheet = 3, range= NULL, col_names = TRUE) Barley_Gff <- read_xlsx("../Annotation.xlsx", sheet = 4, range= NULL, col_names = TRUE) BGff_NCBI<-unique(left_join(NCBI_blastn,Barley_Gff, by ='Trans'))
```

```r
\###################### Data Treatment ######################## ##########################################################
```

### Missing values identification and treatment in R

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#missing-values-identification-and-treatment-in-r)

```r
\#install.packages("missForest") library(missForest) rm(list=ls()) # To delete all variables of workspace
```

### 1. Loading/Reading of data

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#1-loadingreading-of-data)

```r
data <- iris summary(data)
```

```r
\#2 checking about missing data: NA is.na(data)
any(is.na(data)) sum(is.na(data))
```

```r
\#3. In case if you got data with missing values
```

### introduce missing data by prodNA from missForest library

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#introduce-missing-data-by-prodna-from-missforest-library)

### Generate 10% missing values at Random

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#generate-10-missing-values-at-random)

```r
iris.mis <- prodNA(iris, noNA = 0.1) summary(iris.mis) is.na(iris.mis)
any(is.na(iris.mis)) sum(is.na(iris.mis))
```

### TO get missing data information column and row wise

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#to-get-missing-data-information-column-and-row-wise)

```r
colSums(is.na(iris.mis)) #sapply(iris.mis, function(x) sum(is.na(x)))
```

### Row wise NA count

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#row-wise-na-count)

```r
rowSums(is.na(iris.mis))
```

#### Missing value treatment for continuous values

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#missing-value-treatment-for-continuous-values)

### Tastk 1. by dataframe subsetting, to remove categorical variable

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#tastk-1-by-dataframe-subsetting-to-remove-categorical-variable)

```r
head(iris.mis)
## Approach 1: sub-setting 
iris.mis1 <- iris.mis[,1:4] ; head(iris.mis1)
iris.test <- iris.mis[,-5] ; head(iris.test)
# Approach 2. by column names
iris.mis$Species <- NULL; iris.mis
# 3. by select function
iris.mis <- subset(iris.mis, select = -c(Species)); iris.mis
```

### Check summary and dim

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#check-summary-and-dim)

```r
summary(iris.mis) dim(iris.mis)
```

### Task -2: Treatment: NA values

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#task--2-treatment-na-values)

```r
\#1. low amount missing data: drop the data with NA iris.clean <- na.omit(iris.mis)
summary(iris.clean)
```

```r
\#2. Replacment of NA to 0s iris.mis1[is.na(iris.mis1)] <- 0
summary(iris.mis1)
describe(iris.mis1) dim(iris.mis1)
```

```r
\#3. Imputing with Mean/Median/Mode
```

### sapply does not create a data frame, so we can wrap the sapply() function within data.frame().

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#sapply-does-not-create-a-data-frame-so-we-can-wrap-the-sapply-function-within-dataframe)

```r
df_iris_impute_mean <- data.frame( sapply( iris.mis, function(x) ifelse(is.na(x), mean(x, na.rm = TRUE),x) ) ) head(df_iris_impute_mean,5)
```

```r
df_iris_impute_median <- data.frame( sapply( iris.mis, function(x) ifelse(is.na(x), median(x, na.rm = TRUE),x)) ) head(df_iris_impute_median,5)
```

```r
\#4 Add species column again to imputed dataframe df_iris_impute_mean$Species <-data$Species
```

```r
\#5 Prediction Model: create predictive model to substitute missing data
```

### regression, ANOVA, Logistic regression

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#regression-anova-logistic-regression)

```r
\#6. KNN Imputation
```

### R- packages for the treatment of missing values

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#r--packages-for-the-treatment-of-missing-values)

### MICE

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#mice)

### Amelia

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#amelia)

### missForest

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#missforest)

### Hmisc

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#hmisc)

### mi

[svg](https://github.com/bioinfokushwaha/Module-I-WGS-Analysis/wiki/CaseStudy_2#mi)