**Welcome to the BigDataApps wiki!**



##  This repo is created for UMKC graduate for class CS5542 Big Data Analytics and Applications.

## **Aim** 
We have to do 3 basic data analysis on provided datasets.

## **GitHub repository**



![repo](https://github.com/prab-tri/BigDataApps/blob/master/Images/repo.png)

## **Path (Source code and Datasets)**

* [Data set path](https://github.com/prab-tri/BigDataApps/tree/master/Data)
* [Source code Path](https://github.com/prab-tri/BigDataApps/tree/master/Source)

## **Tool used** 
Google Colab

## **YouTube video** 

[YouTube Video](https://www.youtube.com/watch?v=RDFZrfGEVJc&t)

## **Code snippets and outcome** 
Here is the code snippets and its result of initial data analysis.

panda library is imported with alias name as 'pd'. 
Given dataset is uploaded to google drive which is mounted to google colab active session.
filepath is the actual path for dataset which is there on google drive.
Reading the dataset which is in csv format using pandas and read data is stored in dataframe called data.

![code1](https://github.com/prab-tri/BigDataApps/blob/master/Images/cd1.png)

To preview the first 5 rows of dataset, We use method head() on dataframe.

![code2](https://github.com/prab-tri/BigDataApps/blob/master/Images/cd2.png)

Simply running the dataframe name will give top and bottom 5 rows as display.

![code3](https://github.com/prab-tri/BigDataApps/blob/master/Images/cd3.png)

To check the size of data, we use shape funtion.
Here we get 569 rows and 33 clumns.

![code4](https://github.com/prab-tri/BigDataApps/blob/master/Images/cd4.png)

To check the datatypes of all columns, I use dtypes function on data
 
![code5](https://github.com/prab-tri/BigDataApps/blob/master/Images/cd5.png)

Now, We count number of rows having null value of each columns.
I used isnull().sum() methods.
I found that last column has null value for every entry of rows.
![code6](https://github.com/prab-tri/BigDataApps/blob/master/Images/cd6.png)
![code7](https://github.com/prab-tri/BigDataApps/blob/master/Images/cd7.png)

I removed the last column from dataset and verified the size of it.
Now We have columns of 32.

![code8](https://github.com/prab-tri/BigDataApps/blob/master/Images/cd8.png)

I used the info method on dataset. It provides information on index type, column data types, non-null values and memory usage.

![code9](https://github.com/prab-tri/BigDataApps/blob/master/Images/cd9.png)
![code10](https://github.com/prab-tri/BigDataApps/blob/master/Images/cd10.png)

Further, I did analysis on column 'diagnosis'. This column has only 2 unique values.
I calculated count for each value and printed it for information.
There are 212 records diagnosed as 'M' and 357 as 'B'.
It tells that this is cancer data where M = malignant, B = benign.


![code11](https://github.com/prab-tri/BigDataApps/blob/master/Images/cd11.png)

We use describe method to get basic statistical characteristics of each numerical features.
Column diagnosis being type of object is not listed here. It gives us count, mean,
standard deviation, min, max and %centile values for each numerical features.

![code12](https://github.com/prab-tri/BigDataApps/blob/master/Images/cd12.png)

We can also use describe method to include object and bool type columns.
Here we have only one column as non numerical that is 'diagnosis'. It gives count, unique value, top and its frequency over dataset.

![code13](https://github.com/prab-tri/BigDataApps/blob/master/Images/cd13.png)

We observed mean value of each columns where diagnosis value is 'B'.

![code14](https://github.com/prab-tri/BigDataApps/blob/master/Images/cd14.png)

Here, We get mean value of each columns where diagnosis value is 'M'.

![code15](https://github.com/prab-tri/BigDataApps/blob/master/Images/cd15.png)




