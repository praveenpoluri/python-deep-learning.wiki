# Dinesh Kusam
### Class id: 18

# Praveen Poluri
### Class id: 27

# Praneeth Thota
### Class id: 33

## Python Lab assignment1:

### Introduction: 
The accompanying task center around to make one acquainted with python fundamental subjects

### Objectives: 
The objective is to perform 8 tasks which contains basic python and machine learning concepts

### Approaches/Tools: 
We have used Pycharm and Colab.

### Workflow:
### Task1:
 Program to find longest sub string:
Iterating for loop over length of the string by changing the index of string and checking the max length of the substring and returning the substring with maximum length:

![](https://github.com/praveenpoluri/python-deep-learning/blob/master/Lab_1/source/Lab1_Task1.PNG)
Output:
![](https://github.com/praveenpoluri/python-deep-learning/blob/master/Lab_1/source/Lab1_Task1_out.PNG)

### Task2:
  Program to convert list of tuples into Dictionaries:
Iterated for loop over the given list of tuples and read into dictionary:
![](https://github.com/praveenpoluri/python-deep-learning/blob/master/Lab_1/source/Lab1_Task2.PNG)

Output:
![](https://github.com/praveenpoluri/python-deep-learning/blob/master/Lab_1/source/Lab1_Task2_out.PNG)

### Task3:
 Library book management system:
Created Library and student classes, Library class has functions like available books, Requested books, Returned books and student class has functions like request book and return book.  
![](https://github.com/praveenpoluri/python-deep-learning/blob/master/Lab_1/source/Task3_1.PNG)

![](https://github.com/praveenpoluri/python-deep-learning/blob/master/Lab_1/source/Task3_2.PNG)

Output:
![](https://github.com/praveenpoluri/python-deep-learning/blob/master/Lab_1/source/Lab1_Task3_out.PNG)

### Task 4
This Task is to fetch the details of the comparison table from the given link

This is the table and the details that we need to fetch using the beautiful soup
![](https://github.com/praveenpoluri/python-deep-learning/blob/master/Lab_1/source/Task4(1).PNG)

This is the image which explains the code where parsed the webpage and assigned the parsed webpage into a variable and fetched the table data as we have only one table in the url data
![](https://github.com/praveenpoluri/python-deep-learning/blob/master/Lab_1/source/Task4(2).PNG)

### OUTPUT:

This is the image that shows the output which we fetched the table details
![](https://github.com/praveenpoluri/python-deep-learning/blob/master/Lab_1/source/Task4.out.PNG)


### Task 5

In this task we have downloaded a dataset from Kaggle which tells us about the income evaluation based on various factors. This dataset classifies the entire data into two groups who are earning greater than 50K and less than 50K. This data is included with both numeric and non-numeric features.

a) This task is to perform the exploratory data analysis on the downloaded dataset.
This image is for finding the Null values inn the data set and to find the correlation between the target feature and the remaining features and in order to find the correlation between the features, we converted the income feature into integer type where <= 50K is 1 and the other one as 0 and then we find the correlation between the features

![](https://github.com/praveenpoluri/python-deep-learning/blob/master/Lab_1/source/Task5(1).PNG)

And the output for this explains that there are no Null values in the dataset

![](https://github.com/praveenpoluri/python-deep-learning/blob/master/Lab_1/source/Task5.out(3).PNG)

This image shows the correlation between the target feature(income) and the remaining features. We can say that the fnlwgt feature has the less correlation with the target feature.

![](https://github.com/praveenpoluri/python-deep-learning/blob/master/Lab_1/source/Task5.out(2).PNG)

Hence, we removed the features that has less correlation with the income feature and printed the remaining features and this image shows the remaining variables

![](https://github.com/praveenpoluri/python-deep-learning/blob/master/Lab_1/source/Task5.out(4).PNG)

b) This task is to put on the classification algorithms for three different and find the accuracy for the 3 classification algorithms

This image is for splitting the data set into train and test and to explain the code for different classifier techniques and fitting the data and predicting and finding the accuracy

![](https://github.com/praveenpoluri/python-deep-learning/blob/master/Lab_1/source/Task5.PNG)

### Output

![](https://github.com/praveenpoluri/python-deep-learning/blob/master/Lab_1/source/Task5.out(5).PNG)
![](https://github.com/praveenpoluri/python-deep-learning/blob/master/Lab_1/source/Task5.out(6).PNG)

Hence, the accuracy for the svm classifier is highest for this dataset and it is 86.19

### Task6:

 Applied K-Mean clustering on the data and verified best k value using elbow method and evaluated silhouette score:

![](https://github.com/praveenpoluri/python-deep-learning/blob/master/Lab_1/source/Lab1_Task6.PNG)
Output:
![](https://github.com/praveenpoluri/python-deep-learning/blob/master/Lab_1/source/Lab1_Task6_out.PNG)



### Datasets: 
The datasets we have used are
1.[Iris dataset](https://github.com/praveenpoluri/python-deep-learning/blob/master/Lab_1/code/Iris.csv)

2.[Income Evaluation Dataset](https://github.com/praveenpoluri/python-deep-learning/blob/master/Lab_1/code/income_evaluation.csv)

### Parameters: 
We have calculated the accuracy and silheouette score in various tasks

### Conclusion: 
Hence, we conclude that we have accomplished the given tasks successfully and gained handful of knowledge on the basic python and machine learning techniques.



