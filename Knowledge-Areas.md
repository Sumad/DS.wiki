 # Wiki Overview
  Wiki is Useful to outline the Knowledge areas, where proficiency is required in data science  
  ## A. **Tools, Technologies**
  1. **R** - Language for data transformation,visualization and statistical modeling
  2. **Python** - Language for general purpose scripting, useful in data transformation and statistical modeling for 
  production work
  3. **Hadoop** - Distributed Storage platform for big data .
  * HUE as Web UI to see the metadata of Databases, 
  * data warehouse like querying environments - hive and Impala. Hive works with map reduce framework for querying ad 
  computation, Impala is a MPP (Massing processing platform).
  * a file system hdfs, with most often formats used being parquet and avro.
  4. **Spark** - Large Scale and fast computing engine with APIs for R, Python; native language Scala
  * SparkR as a package and
  * sparklyr as a package exposing users to write data transformation, computation scripts in R syntax. The 
  transformations using sparklyr can be written with dplyr syntax.    
     * Transformations can be written in SQL and simply run as spark sql using DBI::DBGetQuery function.
     * Transformation written in dplyr, are converted to sql by a parsing mechanism and then run as spark sql.
       Hive syntax, defined functions are supported.
  * PySpark for python
  5. **H2O** - Large scale, fast machine learning platform, suitable for training models on big data.
  * API available for R, Python. 
  * Can ingest data sources like parquet. The data processing jobs in machine learning implementation are run as
    mapreduce jobs.
  * *sparkling water*, available as a package in R and python, works with spark based implementation of ML computations.   
    The advantage is that one could directly utilize a spark dataframe created from ETL for modeling, but with h2o package   
    the h2o frame is different than a spark data frame.  
  6. **UNIX**  
  * file management  
  * cron job scheduling  

## B. **Machine Learning / Statistical Learning**
1. **Random Variable, Probability, Distributions**  
1.1 Family of Distributions 
    * Expoential - Gamma,  Poisson , Lognormal, Tweedie, Normal, Exponential  
    * Chi-Square, F and t
    * Weibull
2. **Descriptive Statistics, Visualization and Hypothesis testing**  
2.1 Measures of central tendency and variation   
2.2 Statistical Inference
    * ANNOVA ,hypothesis tests for means, proportions
    * Type of errors
    * p value and confidence intervals
    * Sample Size effect on confidence   
3. **Supervised Learning**  
3.1 *Bias vs Variance, Resampling Approaches*  
3.2 *Parametric Approaches* 
    * Naive Bayes  
    * Generalized Linear Models  
    * Splines, GAMs       
  
3.3 *Non-Parametric Approaches*  
    * SVMs  
    * Neural Networks  
    * Decision Trees
    * Bagging, Boosting  
    * Random Forest, GBM           

3.4 *Metrics used in supervised learning*  
    * Types of correlation  
    * Variable Importance Metrics  
    * Weight of Evidence
    * MSE, RMSE, Deviance
    * Gini Index and Entropy - Measure of discrimination
    * Information Gain
    * Gains Curve  
    * ROC, Precision/Recall, Sensitivity/Specificity   

3.5 *Variable selection*  
    * PCA
4. **Unsupervised Learning**
    * K-means clustering  
    * Hierarchical Clustering  
    * Medoid clustering
  
# Books
## Intro. to Statistical Learning
## Kuhn_Johnson_Applied Predictive Modeling
# Industry
## P&C Insurance
### Practitioner's guide to GLMs : CAS Anderson et al
### GLMs for insurance rating : CAS Marl Goldburd, Anand Khare, Dan Tevet
        

### Data Wrangling problems
1. dplyr, tidyr , reshape
2. data.table
3. xls -Saving to xls worksheets

### Plotting uses
1. ggplot2, gridxtra

### Connections and logging utility examples
## Python
# Data Wrangling Problems


