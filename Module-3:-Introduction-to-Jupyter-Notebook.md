**Name**: Amanda H.

**Date**: 04/27/2025

**Course**: BIDD 330 A Sp 25: Data Management, Maintenance, And Reporting

**Assignment 03**

# Introduction to Jupyter Notebook

## Introduction
This document will review lessons learned during Assignment 3’s introduction to Jupyter Notebook.  Topics that will be covered is new things learned about python and Jupyter Notebook, experience loading a .csv file into SSMS, how I might build the final if I did it entirely in Jupyter Notebook, and my experience demoing Databricks.

## Assignment 3 Lessons Learned
### What did you learn about python & Jupyter Notebook?
For python, I learned about magic commands and the head() function.  Magic commands allow a user to execute shell (or command line) commands while running python code.  I was initially unsuccessful in running these commands per the assignment.  However, once I uninstalled and reinstalled Python (as the previous course had use multiple versions), and configured my local PATH environment variable to support running Python the command line without having to invoke python.exe every time, the Jupyter Notebook was able to run successfully.  
The head() function is part of the Pandas library which allows a user to pull the first n rows of da data set.  This is a useful tool for inspecting query data quickly.  There is also a tail() function available that will allow you to grab the last n rows.
Jupyter Notebook was new to me.  I had used a similar product, Apache Zeppelin, some years ago, so the concept of having a linear space to run code was familiar.  I found Jupyter Notebook easy to use, and it was very convenient that we didn’t need to setup a DB connection like we did in Power BI or Tableau, rather just used python code to query the database directly.  I also like that it is easy to share and collaborate on code.
 
### What did you learn about inserting .csv files into SQL Server? How can we apply this to the final?
Inserting .csv files into SQL server using the SSMS UI was very easy, even for a file with 4.5 million rows.  The UI prompts were familiar from our previous course experience using SSIS.  This is one approach we could use for the final to manually seed the raw data in our final project database; if we didn’t want to insert it in via a Python script.

### If you chose Jupyter Notebook as the final, how would you build it?
Without knowing exactly what the final will require, within Jupyter Notebook I would try to build out each of the steps needed to perform the entire ETL and visualization process from the notebook.  The layout and sections for code to run could look like this:
 
![ Figure 1 – Sample Jupyter Notebook for final.](https://github.com/uwamalos/BIDD330_Spring2024/blob/main/Images/Module%203/JupyterFinal.JPG)

_**Figure 1 – Sample Jupyter Notebook for final.**_

### Would you recommend students attempt to build a demo of Databricks or do you think this is above the scope of this certificate?
I would recommend it with reservations.  Success might depend on how resolute/tech savvy the class cohort is.   Following this installation steps from https://phoenixnap.com/kb/install-spark-on-windows-10 seemed pretty straightforward until altering environment variables didn’t have the outcome expected.  After about an hour of troubleshooting the variables, I was able to get Spark up and running and run through the demo on the site with few issues.  Once I moved on to Tim’s demo, everything went smoothly other than needing to properly identify the path to the Bing data file on my machine.  Compared to the many configuration screens and long wait to load the data into SSMS, it was interesting to see how blazing fast Spark was at loading up the 4.7 million row Bing data file.
Having the demo as an extra credit task seems sufficient in this certificate, unless there are going to be future modules created to practice working with Spark.  I’ve heard of Spark/Databricks within the big data and analytics space, so it seems useful to have some awareness of these tools (and it looks like a deeper dive can be taken via the [UWCE's Big Data Technologies certificate](https://www.pce.uw.edu/certificates/big-data-technologies). 

![Figure 2 – Spark loading the 4.7 million rows csv file in .6 seconds](https://github.com/uwamalos/BIDD330_Spring2024/blob/main/Images/Module%203/SparkLoad.JPG) 

_**Figure 2 – Spark loading the 4.7 million rows csv file in .6 seconds**_

![Figure 3 - Final query of the Spark/Databricks demo.](https://github.com/uwamalos/BIDD330_Spring2024/blob/main/Images/Module%203/SparkDemo.JPG) 

_**Figure 3 - Final query of the Spark/Databricks demo.**_

## Summary 
In this document I reviewed the new features in python and Jupyter Notebook, experiences loading .csv data into SSMS and Spark/Databricks, and possible Jupyter Notebook layouts for the final project.