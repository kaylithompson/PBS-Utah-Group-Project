# PBS-Utah-Group-Project

**Group Members:** 

Kayli Thompson and Jose Reyes

**Project Overview**

After the loss of federal funding for public media in 2025, PBS Utah has been operating with a $2 million hole in the budget per year. This project aims to provide a method of identifying new major donors for the coming calendar year to help address some of this gap. For purposes of this project, new major donors are defined as individuals who give $1.2k+ in a given year but gave less than $1.2k in the previous year.

We used XGBoost models to predict 
1 - probability of a donor reaching the major donor threshold in the next year 
and 
2 - expected giving amount if the donor were to reach the major donor threshold

We also used k-means to cluster the constituents into 5 distinct groups ("engagement profiles") and brainstormed reach out strategies for each group.

The model outputs a csv file with the top potential new major donors for the coming year, ranked by the expected giving amount (probability of them reaching major donor status multiplied by their expect giving amount if they were to be a major donor). It also includes their engagement profile name and reach out strategy. The intent behind this list is for PBS Utah to focus their solicitation efforts from the top to the bottom. The file contains each constituent with at least a 1/200 estimated probability of becoming a new major donor in the next year. 

**Synthetic Data Disclaimer**

The project was conducted fully on synthetic data and cannot be assumed to fully match the true dataset. PBS Utah will need to run the model on their real data before applying any numbers or predictions to their potential donors.

**Business Value**

Given this project was conducted with synthetic data, we cannot estimate a dollar amount increase in donations for PBS Utah. Rather, this project has presented a method and a model that PBS Utah can use with their actual donor data to ensure they are prioritizing soliciting the most likely constituents to become a new major donor in the next year.
