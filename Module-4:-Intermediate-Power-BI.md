**Name**: Amanda H.

**Date**: 05/03/2025

**Course**: BIDD 330 A Sp 25: Data Management, Maintenance, And Reporting

**Assignment 04**

# Introduction to Power BI

## Introduction
This document will review lessons learned during Assignment 4’s Intermediate Power BI and how they might be applied to our class final.

## Assignment 4 Lessons Learned
This week we dove into intermediate Power BI techniques.  First, we connected views from the Black_Unemployment database to use in a new dashboard.  Connecting the views and updating the data model wasn’t really any different than what we learned Homework 1, but it was good to reinforce that we want to be using views in our final, and not directly querying the database tables.   
Next, we designed a navigation panel in order to be able to easily navigate between report pages.  Assuming our final will require navigating between multiple pages, I would invest more time getting the panel and button actions configured/perfect on ONE of the pages, then applying it to the other pages.  For the homework, I copied the panel before getting the actions applied to the buttons and had to spend a fair amount of time going page to page and configuring the actions on each page.  I also learned if you don’t uncheck “Data” on your bookmark configuration, filters on a page will get wiped out on navigation – very annoying to discover when one page is completely driven on filters and you have to keep reconfiguring it while testing the navigate.

![Figure 1 – Unchecking the “Data” option for my bookmarks.](https://github.com/uwamalos/BIDD330_Spring2024/blob/main/Images/Module%204/Images/Bookmark_data.JPG)

Figure 1 – Unchecking the “Data” option for my bookmarks.

We learned about TOP N filtering which allows us to see the top or bottom N values for a visual.  I preferred the YouTube video solution for creating a slicer and table combination that offers N values to be selected, over using the built-in filters for each of the visualizations on the dashboard.  For our final, adding TOP N filtering will be useful to help us see trends for top values in our data.   

![Figure 2 - Filtering a specific visual, vs. …](https://github.com/uwamalos/BIDD330_Spring2024/blob/main/Images/Module%204/Images/visualfiltering.png)

Figure 2 - Filtering a specific visual, vs. …

![Figure 3 - Creating a Select Top N table and linking in your DAX query.](https://github.com/uwamalos/BIDD330_Spring2024/blob/main/Images/Module%204/Images/topNtable.png)
 
Figure 3 - Creating a Select Top N table and linking in your DAX query.

Finally, we exported our theme file.  Since I didn’t create a theme to start with, initially this step was confusing because here was no theme to save.  I assume if we did some pre-planning on what theme I wanted to use and needed to share it with others this would be useful.  Unknown if will come into play for the final.  Importing a theme seems more likely at my workplace as there is a team the creates corporate approved themes for PBI and PowerPoint.

## Summary 
In this document I reviewed the lessons learned during Assignment 4’s Intermediate Power BI and how I might apply them to our class final.

