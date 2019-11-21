# Technical Report
## **Gender Disparity in the Workplace**
Project: gender disparity

Annabel Lee, Lee Shi, Ming Yan

```
Info-201: Technical Foundations of Informatics
The Information School
University of Washington
Autumn 2019
```
### 1.0 Introduction
#### 1.1 Problem Situation

In the US, gender inequalities between men and women in the workplace have been observed for a long time. The direct stakeholders target women and men. Indirect stakeholders include: the future generations of girls and boys as the gap greatly affects their lives; the LGBTQ communities which is another minority group overlooked in the paying workforce; companies as a whole because company culture will have to implement not only a change in their policy but a change in attitude of the workforce; and can influence other  countries to push for pay equity.

"Under Title VII of the Civil Rights Act of 1964, employees, job applicants, and union members are protected from sex discrimination at the workplace and at the union hall." ([ACLU](https://www.aclu.org/know-your-rights/sex-discrimination/))
Though policies like these exist, data shows how inequalities in wages between men and women are still observed. It is unfair how 2 people working the same exact job could be paid different amounts based on the factor of one's gender. Many feminist organizations are working within the government sector, educating young generations of equity, and creating awareness towards the public. This issue still affects those around me today and if nothing is done now then future generations will also be affected.

##### 1.2 What is the problem?
Gender disparity in the US workplace is observed specifically through wages and by occupation of women, though policies advocating feminism and equal rights clearly exist. Though there are improvements over the years, we notice that there are still inequitable differences between men and women based on several other factors.

##### 1.3 Why does it matter?
This problem matters because about half the population of people in the labor force are women. "57.1% of women participate in the labor force, compared to 69.1% of men." ([Catalyst](https://www.catalyst.org/research/women-in-the-workforce-united-states/)) Studies have also shown that "women of color have a large gender wage gap and experience significant cumulative lifetime wage loss as a result." ([Catalyst](https://www.catalyst.org/research/women-in-the-workforce-united-states/)) As the US continues to grow more diverse in ethnic background, it also means that the gap will increase even farther apart especially for POC female groups.  

##### 1.4 How it will be addressed?

This problem will be addressed by informing our audiences of all age groups, especially the younger generations of clearly visually communicating what is going on and the trends over time. To create an awareness of who is being directly affected and how it could affect those around them.

### 2.0 MAIN RESEARCH QUESTION
The gender wage gap has been a world-wide issue for long time, however, is it still apparent in the United States of America even after so many feminist progressive movements have been made. Our focus is to explore the difference between male and female employees from the perspective of their yearly incomes across the country. From that, we also want to compare with local data in Seattle, specifically, and how hourly wages as well as number of employees hired are different for each gender.


### 3.0 DATA SETS
### Full-Time, Year-Round Workers and Median Earnings in the Past 12 Months by Sex and Detailed Occupation: 2016
1. **Who created it?**
1. **Why was it created?**
1. **Where did you access it?**
1. **What represents an “observation”?**
1. **What “variables” does each observation have?**
1. **How big is the data set? If it is a sub-set of a larger data set, how was the sub-set created?**
1. **If the data set represents people, who has been included and who has been excluded?**

### City of Seattle Wages: Comparison by Gender - Average Hourly Wage by Department
1. **Who created it?**
1. **Why was it created?**
1. **Where did you access it?** This dataset is intended for public access and use found on https://catalog.data.gov/dataset/city-of-seattle-wages-comparison-by-gender-average-hourly-wage-by-department-382fb.
1. **What represents an “observation”?**
1. **What “variables” does each observation have?**
1. **How big is the data set? If it is a sub-set of a larger data set, how was the sub-set created?**
1. **If the data set represents people, who has been included and who has been excluded?**


### Gender Wage Gap Ratio

"The gender wage gap is the percent by which hourly wages of female workers are less than hourly wages of male workers. It is also often expressed as a wage ratio (women’s share of men’s wages) by subtracting the gap from 100 percent." (Source 1)

1. **Who created it?** Sourced by the CPS ORG of the Economic Policy Institute
1. **Why was it created?** It calculates the gender wage gap ratio between men and women in the labor force based off of demographics
1. **Where did you access it?** The State of Working America Data Library which is a public open data source website found on https://www.epi.org/data/.  
1. **What represents an “observation”?** An observation is surveying a sample and taking the hourly wage and calculating it "in the following manner: If a valid hourly wage was reported, that wage was used throughout our analysis. For salaried workers (those who report only a weekly wage), the hourly wage was the weekly wage divided by the hours worked. Outliers, i.e., persons with hourly wages below 50 cents or above $100 in 1989 dollars (adjusted by the CPI-U-RS consumer price index), were removed from the analysis. These yearly upper and lower bounds are presented in [the data]. CPS demographic weights were applied to make the sample nationally representative.""

1. **What “variables” does each observation have?** "The regression-based gap is based on average wages and controls for gender, race and ethnicity, education, age, and geographic division. The log of the hourly wage is the dependent variable."
1. **How big is the data set? If it is a sub-set of a larger data set, how was the sub-set created?**
This data shows 46 rows of observations from years 1973–2018 calculating the average hourly wage per gender and calculating gender wage gap with the averages. The data is a subsample from of a larger dataset by taking the averages of each year and gender.

1. **If the data set represents people, who has been included and who has been excluded?**
The data includes men and women who are in the labor force— ages 16 and up— but excludes other genders such as the LGBTQ community and of course, retired citizens. "Workers who receive wages, salaries, commissions, tips, payment in kind, or piece rates, excluding self-employed workers."

### 4.0 INFORMATION VISUALIZATIONS


### 5.0 TECHNICAL DESCRIPTION OF SHINY APPLICATION
For the histogram, we want to show the distribution of female yearly income as proportions of male ones under the same job. It is commonly accepted that histogram is good at showing distributions so we used histograms. The histogram shows that most females earn around 75 - 85% of male’s earnings per year. As for the boxplot, we want to look at specific differences. Boxplot is picked because it shows clearly where the mean and outliers located. When putting two boxplots vertically together, it is easy to compare them.

### 6.0 CONCLUSION
(1) The strengths and weaknesses of the project; (2) The
main lessons that you learned; and (3) The future work that you or someone else might pursue.

### 7.0 References
[1] Economic Policy Institute, State of Working America Data Library, “[Gender Wage Gap](https://www.epi.org/data/#?subject=wagegap-mf),” 2019.

[2]

[3]

### APPENDIX 1: DATA DICTIONARY
### APPENDIX 2: REFLECTIONS

* **Annabel Lee:** This project was challenging as a group because we originally struggled with trying to find data that fit the conditions of the requirement (over 200 observations with 5 columns) that could potentially relate to our ramen ratings dataset. After looking altogether on the internet, it was too difficult and seemed forceful to create assumptions and prove a point with data that did not seem sufficient. Thus we decided to change our direction completely to a topic that felt more relevant and with more accessible sources. We also learned how to communicate better and check-in with each other more often as the deadline approached. Personally, I will work on letting my group mates know more honestly where I am at and if the load is too much or not. This project positioned me to be the thinker and person that makes the connections within the data. In the near future of this project, I am interested in seeing how our discoveries with gender gap in wages is portrayed interactively.   
* **Ming Yan:** During the preparation of this project, I have learned the importance of team working and communication. From a technical perspective, Shiny is not extremely hard and it is pretty fun to learn, however, it is very difficult to transform plots from ggplot to Shiny, and we got stuck when building a boxplot. In the future, everything will be planned forward well before this time so that each team member could contribute more equally and we should get in touch with the teaching team more frequent too. As for the project itself, more in depth analysis of the graphs will be done, and the graphs themselves will be improved to be easier to be interpreted and understood.

* **Lee Shi:**
### APPENDIX 3: USE OF ENVISIONING CARDS
[Indirect Stakeholders](https://www.envisioningcards.com/envision_pdfs/Stakeholders-Indirect-Stakeholders.pdf)
