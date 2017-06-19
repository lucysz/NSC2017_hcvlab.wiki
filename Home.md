# 06/15-16/2017
   We tried to figure out the way to present the arrival time, intake time and check out time for each person on each day, kind of like the Gnatt Graph. We tried to present such graph using the library Timevis but we don't know how to separate one bar as two time periods and we could not make such graph in Tableau either. So we are doing the graph using D3 right now. We probably would use the d3.scaleTime() function and make y axis as indexes and z axis as the time. We will continue working on visualizing the data in next week. 

# 06/14/2017
   Today we went to visit the Northampton Survival Center(NSC) and the trip helped me solve some really confusing points. For example, the arrival time was self-reported by people, which means we could not guarantee that the time was the true time they actually arrived. Some of them believed that the by reporting the arrival time early enough, they would have potential benefit, etc.   
   
   We went through the whole process when a person comes to survival center for help: waiting before opening hour, getting number from the reception desk, waiting for the number been called, going through all documents and IDs and waiting for his/her number been called in each desk. Sarah, the program director had another concern about the inner transportation of NSC; People tend to wait in lines in front of each food desk but not to sit in the chairs that are prepared. However, the automatically-formed lines would block the doors and prevent people from coming into the center. Some possible solutions include: rearranging the walls and potentially blocking the lines, making the seats more obvious by hanging out some signs, etc.   
   
   We showed Sarah the graphs we made and it is interesting to see that people are more likely to wait longer in Monday, Wednesday and Friday than they are in Tuesday and Thursday. The busiest day are Monday and Friday because people thought that they could get the most fresh food on Monday and the more food on Friday because NSC want to used up all the food storage. Such thoughts in someway explains the difference of how long people wait during weekdays.   
   However, as we calculated the waiting time as the intake time minus the arrival time, which was incomplete. For next step, we want to recreate our graph by separating the difference between arrival time and intake time and the difference between the checkout time with the intake time. (timevis library in R) In the version of graph we have right now, there is a common gap from 12:00pm-1:00pm that almost no person would come, we guessed that the reason is that people would usually have lunch during this time period. But Sarah suggested that people would thought in opposite way---as everyone are having lunch during that time, if I went to the survival center during that time, it wold take very short time for me to get what I want. We need to re-make our graph and check whether the lunchtime gap is still common in our new graph.

# 06/09/2017

Today we got the data from 15th to 26th of May and we combined the data with the first 15 days of May. I have also recorded the weather data(rain/not rain) for each day and each time period. I am also thinking about recording the predected weather data into the file but as we started to collect the weather forcast reported data on May 23rd, only 3 days available in May, doing analysis of people's psychological factor is kind of meaningless. We would continue collecting the data and wait for the data in June. Something we are thinking about to play with the data:  
<b>1. Doing the same thing we did for the data in April and first half of May to the whole data set we have right now.   
2. QDA analysis with the previous dataset only predicted about 44% of the test data, we would like to do the analysis again with a liitle bit larger dataset. If it still predicts less than half of the test data, then quadratic model probably is not a appropriate model.   
3. Coming up with some of the questions and unclear points about the survival center and preparing these questions for the visit to survival center. </b>


# 06/08/2017
The reason that more people tend to come when the date is approaching the end of a month is that many of people have the food stamps which are distributed to each family at the beginning of each month. When people run out of the food stamp, they will come to the survival center for the help of nutrition and food supply. Today we combined the analysis with the food stamp data we have. We put the data into the tableau and filter the scatterplot using stamp so that we checked the correlation between the date and the number of people coming each day separately for people with food stamp and people with out. We saw that the trend line for people without food stamp is flat without much fluctuation within one month but for the people with food stamp, the trend line is dramatically upward sloping. So we believe that the fluctuation of number of people coming each day is correlated with the food stamp.

# 05/31/2017
Finished writing the report for the survival center and uploaded on the slack group for proof reading.   
Here are some thoughts that we have after doing the analysis and the tests:  
  
1. More data is needed to find the effect of weather(rain or not rain) on number of people coming each day and people’s waiting time. For the data we have and the test we have done so far, we cannot conclude that there is a relationship between weather and number of people coming each day and people’s waiting time.   

2. There are noticeable correlation between demographical features, such as the relationship between language spoken at home and income per capita.  
  
3. More people tend to come when the date is approaching the end of a month. The center could work on convincing people to come at different dates and therefore avoid too many people coming on certain days. However, since only two months of data are available, we cannot conclude that the increasing trend will occur in every single month.

# 05/30/2017
Finishing all the analysis of demographic group information and find the relationship(dependent or independent) between any two pairs of factor of interest using Chi-square test in RStudio: WIC, Fuel Assist, MassHealth, Level of Income, Language, Transportation, Living Area.   

And use Tableau to plot the 8 most significantly dependent factors among the 14 pairs of significantly dependent pairs. 
We spent the whole day writing the report of what we have down so far and what the conclusion we can draw from the analysis we made. The report will be finished by noon tomorrow and will be sent to Northampton Survival Center. We hope more data would be provided in the future.   

Summary:   
In the previous 2 weeks, we cleaned up the data and made the analysis. We used the linear regression and Tableau to figure out the relationship between # of people coming each day and the weather of that day, the relationship between the time that people waited before intake time and the weather of that day. Both of the two tests yielded insignificant p-value and we could not reject the null hypothesis.  
Then we used quadratic discriminant analysis(QDA) to test how much our model could predict the demographic information if we know the weather of a certain day. However, by comparing the training and test data, our model only predicts 44%. 
The last thing we did was comparing two factors of interest and check the relationship between the two factors(independent or dependent). We used Chi-square test for testing each pair of the factors of interest and found out 14 pairs of significantly dependent factors of interest. We used Tableau to plot the factors and the bar plots were included in the report that we sent to the survival center. Car vs. Northampton is the most significantly dependent pair, Health insurance vs. Income, Level of income vs. Language are the following two.  
*Bonus point: we also find a interesting pattern within each month. If we make the x-axis to be the date in each month and the y-axis to be the # of people coming each day, the data points have a upward sloping trend, which means people are most likely come at the end of each month. We hope the pattern would be more obvious if we have enough data. 


# 05/26/2017

We added new columns: English.speaker, car, level.of.num.of.ppl, and Northampton using R. English.speaker categorizes the data into English speaker or not (TRUE/FALSE) using language.spoken.at.home. car categorizes the data into people driving a car or not (TRUE/FALSE). level.of.num.of.ppl uses the total average of number of people who came that day to compare num.of.people.that.day per date (Less/Average/Above). Northampton categorizes the data into living in Northampton or not, using town....Temp..means.homeless. (TRUE/FALSE). We are now trying to compare information in certain demographic groups, such as the difference between the health insurance of English and non-English speaker, etc. 


# 05/25/2017

We added open_time, wait_open, and arrive_before_after columns to the May dataset. open_time refers to the time that the survival center opened that day depending on the day of the week. wait_open refers to the waiting time in minutes, calculated by subtracting open_time from time.arrived. In the combined dataset, we calculated income.per.person by dividing monthly.household.income by household_size. We used that income.per.person to categorize the level of income into Low, LowMed, Med, MedHigh, and High, depending on the 20%, 40%, 60%, and 80% quartile of the values. We removed any pieces of data that seemed strange, such as Florence misspelled as Flonrece and a date value being in the language.spoken.at.home column. We have cleaned up all the data in May and April and upload it in R for qda test. Due to the limited data we have, the recent model only predicts about 48% of test conditions. Because almost all people use cars and speak English, the qda does not apply for "transportation" and "language". (Error message: Error in qda.default(x, grouping, ...) : rank deficiency in group 0)  

Some of concerns we have:  

Please rain more often. Only two days in May are rainy days. When we have more data of rainy days, we can do linear regression of #people come each day and how much they wait. (groups="rain","no_rain")  

Ways to deal with the small groups of data. Even more data comes, this problem still cannot be solved. Maybe we need more data and analyze the data belong to these specific groups. (e.g only analyze the group of people who speak Spanish, Latino...)  
More data& More data The percentage of the prediction would probably increase if we have more data. So, dear Professor Crouser, when can we get all the data in May? :) After discussing with Jordan, we decided to make some changes to the columns which have groups under-represented( such as "Languages","Location",and "Transportation"). For example, for languages, we altered languages other than English all as "Non-English", and therefore the factor can be used in the QDA. Also, through calculating the average number of people coming everyday, we added a column to specify whether less people are coming on that day or more people are coming.


# 05/24/2017

There were some rows of data in the May dataset that the values of time.arrived and intake.time were switched, so we fixed those specific rows with Excel. We divided the combined data file into two different data sets, one for April and the other for May. For April, we got rid of the two columns time.arrived and time_waited_minutes because those values were not given in the dataset.
