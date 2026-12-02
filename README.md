# EXNO2DS
# AIM:
      To perform Exploratory Data Analysis on the given data set.
      
# EXPLANATION:
  The primary aim with exploratory analysis is to examine the data for distribution, outliers and anomalies to direct specific testing of your hypothesis.
  
# ALGORITHM:
STEP 1: Import the required packages to perform Data Cleansing,Removing Outliers and Exploratory Data Analysis.

STEP 2: Replace the null value using any one of the method from mode,median and mean based on the dataset available.

STEP 3: Use boxplot method to analyze the outliers of the given dataset.

STEP 4: Remove the outliers using Inter Quantile Range method.

STEP 5: Use Countplot method to analyze in a graphical method for categorical data.

STEP 6: Use displot method to represent the univariate distribution of data.

STEP 7: Use cross tabulation method to quantitatively analyze the relationship between multiple variables.

STEP 8: Use heatmap method of representation to show relationships between two variables, one plotted on each axis.

## CODING AND OUTPUT
        <<INCLUDE YOUR CODING AND OUTPUT SCREENSHOTS>>
```
import pandas as pd
df = pd.read_csv("titanic_dataset.csv")
print(df.head(10))
```
<img width="390" height="399" alt="image" src="https://github.com/user-attachments/assets/7e79b644-7759-49cc-bea1-29de23ee7cd3" />
```



df.info()
df.shape
df.set_index("PassengerId",inplace=True)
df.describe()



```
<img width="353" height="190" alt="image" src="https://github.com/user-attachments/assets/56d50994-e304-47e0-8f15-ed2f5963f515" />
```



df.isnull().sum()


```
<img width="105" height="141" alt="image" src="https://github.com/user-attachments/assets/3f874fdd-a9a9-46b1-85e1-39e2b22910bb" />
```


df.duplicated().sum()
df.nunique()


```
<img width="102" height="145" alt="image" src="https://github.com/user-attachments/assets/222aba22-36e5-440a-9e5e-db6d51ab6ac5" />
```


df["Survived"].value_counts()


```
<img width="135" height="57" alt="image" src="https://github.com/user-attachments/assets/d744f953-06e5-4f81-8504-2ece9c0a8c1d" />

# RESULT
        <<INCLUDE YOUR RESULT HERE>>
