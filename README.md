# ENGR315-Final-Project-
Project Group 19: Alex Otti, Andrew Fricke, Josh Hostetter

## Motivation and Dataset Overview

Area of interest and motivation: All three of us have an interest in civil engineering, with two of us working in traffic and transportation. We wanted to analyze motor vehicle collision data to better understand the relationship between traffic volume, time of day, location, and crash frequency.

Dataset name and public download URL: Motor Vehicle Collisions – Crashes (NYC Open Data)
https://catalog.data.gov/dataset/motor-vehicle-collisions-crashes

Secondary dataset: NYC Automated Traffic Volume Counts
https://data.cityofnewyork.us/Transportation/Automated-Traffic-Volume-Counts/7ym2-wayt/about_data

Dataset origin and collection: The collision dataset was collected by the City of New York and consists of police reports filed for motor vehicle collisions that resulted in an injury, death, or property damage exceeding $1,000. The dataset can be downloaded as a CSV, JSON, or XML file and contains over 100,000 data points. The collision data used in our intersection analysis ranges from July 27, 2012, to January 7, 2025.

The secondary traffic volume dataset was collected throughout New York City and contains traffic measurements recorded in 15-minute intervals. This dataset was used to estimate average daily traffic (ADT) at intersections and calculate crash frequencies relative to estimated traffic exposure.

Relevant data: The collision dataset includes the date and time of each crash, ZIP code, latitude, longitude, borough, street name, cross street name, number of injuries, number of fatalities, contributing factors, collision ID, and vehicle types. The traffic volume dataset includes the date and time of measurements, vehicle counts, borough, street names, connecting streets, segment IDs, and directions of travel. These datasets allow us to answer a wide range of transportation-related questions.

## Selected Question 1:

What 15-minute interval has the most crashes? Which interval produces the highest number of fatal accidents and the highest percentage of fatal crashes?

Analysis method: Analyze each unique 15-minute period to determine which has the highest number of crashes, highest number of fatal crashes, and highest percentage of fatal crashes.

Expected finding/inference: We expect the highest number of crashes to occur during rush hour when traffic volumes are typically higher.

Figure 1: Line plots displaying the total number of crashes, fatal crashes, and fatal crash percentages for each 15-minute interval throughout the day.

## Selected Question 2:

What intersection produces the most crashes relative to average daily traffic?

Analysis method: Identify each unique intersection combination where crashes occur and calculate the total number of crashes at each location. Match these intersections with estimated average daily traffic using the secondary traffic volume dataset. Calculate the number of crashes relative to estimated traffic exposure and perform a multivariate linear regression to determine the relationship between traffic volume, borough, and crash frequency.

Expected finding/inference: We expect intersections with higher average daily traffic to experience more crashes. However, intersections with the highest total crash counts may not necessarily produce the highest number of crashes relative to traffic volume.

Figure 2: A ranked bar chart displaying the top 10 intersections based on crashes per million estimated vehicles, a scatter plot comparing actual and predicted crash counts, and a bar chart displaying standardized multivariate regression weights.

## Selected Question 3:

Which of the five most traveled boroughs had the most accidents involving cyclists that resulted in deaths or injuries?

Analysis method: Analyze each borough to determine the number of cyclist-related injuries and fatalities and compare these results with available traffic volume data.

Expected finding/inference: We expect boroughs with higher traffic volumes to experience more cyclist-related accidents.

Figure 3 placeholder: Data plots comparing cyclist-related injuries and fatalities across the five boroughs. The dataset includes all five boroughs and columns recording the number of cyclists injured and killed.

## Sub-Task 4

### Question 1:

"What 15-minute interval has the most crashes? Which has the highest percentage of fatal crashes? Which produced the highest number of fatal accidents?"

What metric might be calculated from that data that could help your analysis?

Total number of crashes per 15-minute interval, number of crashes in each interval that resulted in at least one fatality, and percentage of crashes resulting in fatalities. Intervals may be collected by creating 1,440 unique rolling windows and sorting each crash into the applicable intervals. Each crash should fit into 15 different windows, allowing us to identify the unique 15-minute interval with the most crashes.

If any additional Python packages would be useful in analysis:

Pandas is useful for organizing and analyzing data, NumPy is useful for processing data and performing calculations, and Matplotlib is useful for graphing the results.

What type of plot or visualization would be helpful?

A line plot with the start of each 15-minute interval on the x-axis and the number of crashes on the y-axis. Additional plots can represent fatal crashes and fatal crash percentages throughout the day.

### Question 2:

"What intersection produces the most crashes relative to average daily traffic?"

What metric might be calculated from that data that could help your analysis?

Total number of crashes at each intersection, estimated average daily traffic, estimated total vehicle exposure, and the number of crashes per million estimated vehicles. Average daily traffic was estimated using available traffic measurements from adjacent roadway segments.

Estimated vehicle exposure was calculated by multiplying the estimated average daily traffic by the total number of days in the crash study period.

Estimated Vehicles = ADT x Number of Study Days

The traffic-normalized crash frequency was calculated by dividing the total number of crashes by the estimated vehicle exposure and multiplying the result by one million.

Crashes per Million Estimated Vehicles = (Total Crashes / Estimated Vehicles) x 1,000,000

A sensitivity analysis was also performed using minimum ADT thresholds of 0, 100, 500, and 1,000 vehicles per day to determine how unusually low traffic estimates affected the resulting crash frequencies.

Multivariate linear regression was performed using ADT and borough as independent variables and total crash count as the dependent variable. R-squared, root mean squared error (RMSE), and standardized regression weights were calculated to evaluate the model.

If any additional Python packages would be useful in analysis:

Pandas was used for organizing, grouping, and matching datasets. NumPy was used for numerical calculations and multivariate linear regression. Matplotlib was used to graph the results, and Pathlib was used to manage dataset and output file locations.

What type of plot or visualization would be helpful?

A ranked bar chart comparing the top 10 intersections by traffic-normalized crash frequency, a scatter plot comparing actual crash counts with predicted crash counts, and a bar chart displaying standardized multivariate regression weights.

### Question 3:

"Which of the five most traveled boroughs had the most accidents involving cyclists that resulted in deaths or injuries?"

What metric might be calculated from that data that could help your analysis?

Amount of daily traffic between streets and boroughs, number of cyclist-related accidents resulting in fatalities or injuries, and cyclist-related injuries and fatalities relative to available traffic volume measurements.

If any additional Python packages would be useful in analysis:

Pandas, SciPy, NumPy, and Matplotlib.

What type of plot or visualization would be helpful?

A graph showing cyclist deaths and injuries over a period of time across different boroughs.

## RESULTS:

### Question 1:

Using a 15-minute rolling window method, we loaded the data and used NumPy to calculate crash frequencies and perform data analysis. We used Matplotlib to graph the results. We converted the crash times into minutes after midnight and calculated a unique 15-minute window for each minute of the day, resulting in 1,440 different rolling windows. We also calculated the percentage of crashes that resulted in fatalities.

The results from Question 1 are as follows:

MOST CRASHES

Time: 16:46 to 17:01  
Total crashes: 53,134  
Fatal crashes: 39  
Fatal crash percentage: 0.0734%

MOST FATAL CRASHES

Time: 18:37 to 18:52  
Total crashes: 30,661  
Fatal crashes: 62  
Fatal crash percentage: 0.2022%

HIGHEST FATAL CRASH PERCENTAGE

Time: 04:05 to 04:20  
Total crashes: 6,334  
Fatal crashes: 53  
Fatal crash percentage: 0.8368%

### Question 2:

Using the NYC Motor Vehicle Collisions dataset, we loaded the data and used Pandas to organize and analyze the number of crashes occurring at each intersection. We identified intersections using the borough, street name, and cross street name. Street names were standardized to improve matching between the collision and traffic volume datasets. We then grouped matching intersections and calculated the total number of crashes at each location.

The updated analysis identified 35,399 intersections with usable crash records. We obtained a secondary traffic volume dataset and restricted the traffic measurements to the same date range as the collision dataset. Traffic measurements were grouped into complete daily measurement periods consisting of 96 unique 15-minute intervals. These measurements were used to estimate average daily traffic at intersections using adjacent roadway segments.

The analysis identified 1,283,010 usable traffic measurements, 11,927 complete directional traffic measurement days, and 2,292 intersections with estimated ADT values. Of the original 35,399 intersections, 1,301 were successfully matched with estimated traffic data, resulting in a match percentage of 3.68%.

The results from Question 2 are as follows:

DATASET SUMMARY

Crash study start date: July 27, 2012  
Crash study end date: January 7, 2025  
Approximate study duration: 12.45 years  
Intersections with usable crash records: 35,399  
Usable traffic measurements: 1,283,010  
Complete directional traffic measurement days: 11,927  
Intersections with estimated ADT: 2,292  
Intersections matched to ADT: 1,301  
Percentage of intersections matched: 3.68%

MOST CRASHES

Intersection: Major Deegan Expressway and West Fordham Road  
Borough: Bronx  
Total crashes: 552

SECOND MOST CRASHES

Intersection: Flatbush Avenue Extension and Tillary Street  
Borough: Brooklyn  
Total crashes: 468

THIRD MOST CRASHES

Intersection: Bruckner Boulevard and Hunts Point Avenue  
Borough: Bronx  
Total crashes: 432

HIGHEST TRAFFIC-NORMALIZED CRASH FREQUENCY (UNFILTERED)

Intersection: 32 Avenue and 90 Street  
Borough: Queens  
Total crashes: 15  
Estimated ADT: 3.2 vehicles per day  
Estimated total vehicles: 14,553.6  
Crashes per million estimated vehicles: 1,030.673

The unusually low estimated ADT of 3.2 vehicles per day produced a disproportionately high normalized crash frequency. To determine how these low traffic estimates affected our results, we performed a sensitivity analysis using four different minimum ADT thresholds.

SENSITIVITY ANALYSIS RESULTS

Minimum ADT: 0 vehicles per day  
Intersections remaining: 1,301  
Percentage of matched intersections retained: 100.00%  
Highest crashes per million estimated vehicles: 1,030.673

Minimum ADT: 100 vehicles per day  
Intersections remaining: 1,299  
Percentage of matched intersections retained: 99.85%  
Highest crashes per million estimated vehicles: 38.682

Minimum ADT: 500 vehicles per day  
Intersections remaining: 1,272  
Percentage of matched intersections retained: 97.77%  
Highest crashes per million estimated vehicles: 17.124

Minimum ADT: 1,000 vehicles per day  
Intersections remaining: 1,228  
Percentage of matched intersections retained: 94.39%  
Highest crashes per million estimated vehicles: 17.124

Based on the sensitivity analysis, we selected a minimum ADT threshold of 500 vehicles per day. This threshold retained approximately 97.77% of the matched intersections and produced the same highest-ranked intersection as the 1,000-vehicle threshold.

HIGHEST TRAFFIC-NORMALIZED CRASH FREQUENCY (FILTERED)

Intersection: Avenue C and Ocean Parkway  
Borough: Brooklyn  
Total crashes: 100  
Estimated ADT: 1,284 vehicles per day  
Estimated total vehicles: 5,839,632  
Crashes per million estimated vehicles: 17.124

SECOND HIGHEST TRAFFIC-NORMALIZED CRASH FREQUENCY (FILTERED)

Intersection: Linden Boulevard and Rockaway Avenue  
Borough: Brooklyn  
Total crashes: 217  
Estimated ADT: 4,769.5 vehicles per day  
Crashes per million estimated vehicles: 10.004

THIRD HIGHEST TRAFFIC-NORMALIZED CRASH FREQUENCY (FILTERED)

Intersection: 169 Street and Hillside Avenue  
Borough: Queens  
Total crashes: 50  
Estimated ADT: 1,120.571 vehicles per day  
Crashes per million estimated vehicles: 9.811

MULTIVARIATE LINEAR REGRESSION RESULTS

We performed a multivariate linear regression using estimated ADT and borough to predict the total number of crashes at each intersection. The Bronx was used as the reference borough, allowing the remaining boroughs to be compared while accounting for estimated traffic volume.

UNFILTERED REGRESSION RESULTS

Intersections analyzed: 1,301  
Intercept: 20.086517  
ADT: 0.001607  
Brooklyn: -4.788916  
Manhattan: -6.111853  
Queens: -14.229918  
Staten Island: -23.899737  
R-squared: 0.1618  
RMSE: 31.8378

FILTERED REGRESSION RESULTS

Intersections analyzed: 1,272  
Intercept: 20.083936  
ADT: 0.001616  
Brooklyn: -4.765167  
Manhattan: -6.423646  
Queens: -14.372234  
Staten Island: -24.195499  
R-squared: 0.1591  
RMSE: 32.1483

STANDARDIZED REGRESSION WEIGHTS (UNFILTERED)

ADT: 12.7122  
Brooklyn: -2.2826  
Manhattan: -2.4007  
Queens: -6.3046  
Staten Island: -5.4646

STANDARDIZED REGRESSION WEIGHTS (FILTERED)

ADT: 12.7707  
Brooklyn: -2.2738  
Manhattan: -2.5332  
Queens: -6.3182  
Staten Island: -5.5545

ADT produced the largest absolute standardized regression weight, indicating that it had the strongest standardized association with crash frequency among the variables included in the model.

We used Matplotlib to generate three figures displaying the traffic-normalized crash frequencies, actual versus predicted crash counts, and standardized multivariate regression weights. The original figures represent the unfiltered analysis and were retained to demonstrate the initial results and the influence of unusually low traffic estimates.

### Question 3:

The Python uses panda and matplotlib to import, process and analyze the New York City motor vehicle collision data to identify patterns in cyclist crashes across the five boroughs: Bronx, Brooklyn, Manhattan, Queens, and Staten Island. The primary objective is to determine which borough experiences the highest number of fatal cyclist crashes, calculate the total number of cyclist deaths, and identify the number of crashes that resulted in cyclist injuries without fatalities. The program was able to filter and identify the crashes involving cyclist fatalities (deaths greater than zero) and injury-only crashes (injuries greater than zero and deaths equal to zero), the program was also able to rank boroughs according to fatal cyclist crashes, extracts the five boroughs for comparison and identify the boroughs with the highest and lowest fatal crash totals.

RESULTS ARE AS FOLLOWS 

TOTAL NUMBER OF FATAL CYCLIST CRASHES BY BOROUGHS:

Brooklyn: -77
Manhattan: -46
Queens: -44
Bronx: -29
Staten Island: -4

TOTAL CYCLIST CARSHES THAT LED TO DEATHS

201

CYCLIST CRASHES RESULTING IN INJURIES ONLY

54638

BOROUGH WITH THE MAXIMUM FATAL CYCLIST CRASHES:

BROOKLYN - 77

BOROUGH WITH THE MINIMUM FATAL CYCLIST CRASHES:

STATEN ISLAND - 4


## CONCLUSIONS:

### Question 1:

The results show that crash frequency and severity vary depending on the time of day. The greatest number of crashes occurred during the afternoon rush hour, supporting our original expectation that crashes would occur more frequently during periods of higher traffic volume. We can also see that the most fatal crashes occurred during the evening. The highest percentage of fatal crashes, however, occurred in the early morning around 4 a.m. Potential contributing factors could include impaired driving, driver fatigue, reduced visibility, and higher travel speeds during periods of lower traffic. Additional analysis would be required to determine whether these factors contributed to the results.

### Question 2:

Based on our analysis, the intersection of Major Deegan Expressway and West Fordham Road in the Bronx experienced the highest number of recorded crashes, with 552. The Bronx contained four of the top 10 intersections with the most crashes, while Brooklyn contained three, Manhattan contained two, and Queens contained one. This suggests that several intersections in the Bronx and Brooklyn experience particularly high crash frequencies.

We originally expected intersections with higher average daily traffic to experience more crashes. After obtaining the secondary traffic volume dataset, we were able to estimate average daily traffic and calculate crash frequencies relative to estimated traffic exposure. Before applying a minimum ADT threshold, the intersection of 32 Avenue and 90 Street in Queens produced the highest normalized crash frequency of 1,030.673 crashes per million estimated vehicles. However, its estimated ADT of only 3.2 vehicles per day raised concerns regarding the accuracy of the traffic estimate.

After performing a sensitivity analysis and applying a minimum ADT threshold of 500 vehicles per day, the intersection of Avenue C and Ocean Parkway in Brooklyn produced the highest normalized crash frequency among the qualifying intersections, with 17.124 crashes per million estimated vehicles. This intersection experienced 100 recorded crashes and had an estimated ADT of 1,284 vehicles per day. These results demonstrate that intersections with the highest total number of crashes do not necessarily have the highest number of crashes relative to traffic exposure.

The multivariate linear regression identified a positive relationship between estimated ADT and crash frequency, supporting our original hypothesis. The filtered ADT coefficient of 0.001616 indicates that an increase of 1,000 vehicles per day was associated with approximately 1.616 additional predicted crashes over the study period, holding borough constant. However, the filtered regression produced an R-squared value of 0.1591, indicating that ADT and borough only explained approximately 15.91% of the variation in crash counts. Additional factors such as speed limits, intersection geometry, traffic signals, and roadway conditions could potentially improve the model.

Several limitations and sources of error were identified throughout the analysis. Of the 35,399 intersections with usable crash records, only 1,301 could initially be matched with estimated ADT values, resulting in a match percentage of 3.68%. After applying the minimum ADT threshold of 500 vehicles per day, 1,272 intersections remained, reducing the percentage of original intersections included in the analysis to approximately 3.59%. The program continued to display the original match percentage and unfiltered top 10 intersections, while the updated regression analysis utilized the filtered dataset. This discrepancy should be considered when interpreting the program output and resulting figures.

Additionally, ADT values were estimated using available measurements from adjacent roadway segments rather than directly measured intersection traffic volumes. Traffic measurements were not continuously collected throughout the entire study period, requiring assumptions regarding the consistency of traffic volumes over time. The minimum ADT threshold was selected for exploratory analysis and is not an established transportation engineering standard. The regression results represent associations rather than causation, and model performance was evaluated using the existing dataset rather than independent validation data.

Due to these limitations, the results should be considered approximate representations of crash frequency relative to estimated traffic exposure rather than validated intersection crash rates. The limited number of matched intersections also prevents us from determining whether the highest-ranked intersection is the most dangerous intersection throughout all of New York City.

### Question 3:

As seen above the program successfully analyzes NYC motor vehicle collision data to identify cyclist fatalities and injury-only crashes across the five boroughs. By using Python functions such as Pandas and Matplotlib, the program efficiently processes a large dataset, calculates the required statistics, ranks boroughs, and presents the findings through graphical comparisons, which provides insight into the distribution of cyclist crashes across NYC boroughs. As anticipated, the two boroughs with the most crashes are the two most common and busy boroughs (Brooklyn and Manhattan), with more traffic activities, congested intersections, limited and narrow spaces, population density and bicycle usage in NYC. 

## Project and Course Reflection

## Alex Otti
This project and course was a valuable opportunity to learn and apply the programming and signal-processing concepts learned throughout the course to a practical engineering problem. Developing a Python programs to analyze course projects such as Covid data, guitar recordings, and of course NYC collision data. One of the biggest surprises was how much information is contained within a data set and how codes are able to filter and manipulate such large data to solve, graph and calculate solutions.

Throughout the course assignments and projects, I learned the importance of understanding the dataset before choosing an analysis method. Selecting an appropriate processing technique was not always straightforward, and I had to consider which information on the data set that would influence the results. Some assignments required more troubleshooting than expected, particularly when dealing with file paths, unfamiliar Python libraries, and errors in code. However, these challenges helped me sharpen my skills and I learned a lot from those problems.

The project helped me grow my Python programming skills, particularly in using libraries such as NumPy, SciPy, Pandas, and Matplotlib. I became more comfortable troubleshooting errors, organizing code into functions, working with file paths, and interpreting numerical results and graphs. I also improved my ability to approach problems systematically rather than immediately trying to write code without fully understanding the data or the expected outcome.

In terms of study and work habits, the course taught me the importance of patience, consistency, and problem-solving. I learned that errors are a normal part of programming and that understanding why something does not work is just as important as finding a solution. I also recognized the value of starting assignments early and allowing enough time to test and refine my work. I found that the assignments were a great way to practice what is being taught in class and to help prepare for the larger cumulative assignments and project. 

Anndrew Fricke

This course has tuaght me lots of valuable skills with python and helped me expand upon my base of pythong understanding. Using python to disect real world data like in our cullimanting assigsments gave me a scope to see how these skills can be applied to a variety of problems and applications. It also taught me avenues for finding documentation on things I didn;t understnad and how to follow the documentation, which will be useful in the future even with different coding langues. This project helped teach me how to take a massive chunk of data and break it into workable parts to get actually useful information out of it. The project also imppoved my underingstanding of Numpy, Pandas and matplot, understandnign how each of them can be used to solve problems. This problem taught me a lot in the way of problem solving, having to seek out information on things I didn't understand at the time. Furthermore, this showed me how there can be mutupple different way to accomplish the same goal. Overall, the problem sovling skills and information I learned im this class will contiune to aid me the rest of my time at JMU.

## Josh Hostetter
Overall, I enjoyed applying computational methods to a real-world transportation engineering problem. I was surprised by the amount of data cleaning required to combine the collision and traffic datasets and how significantly low traffic estimates affected our results. I learned the importance of data normalization, sensitivity analysis, and recognizing the limitations of a dataset. If I were to complete this assignment again, I would evaluate the datasets more thoroughly beforehand and establish a clearer methodology to reduce debugging and improve efficiency.

Throughout this semester, I have become more confident in my Python programming, data analysis, and problem-solving abilities. My work habits have improved, especially when breaking complex problems into smaller tasks, although I could still improve my time management. The lectures, labs, and assignments prepared me well for the final project, and I appreciated being able to investigate a topic related to civil engineering. I would recommend incorporating more examples of cleaning and combining large real-world datasets to better prepare students for similar projects.

## ACTIONS THAT NEED TO BE COMPLETED:

## REFERENCES:

NYC Open Data. Motor Vehicle Collisions – Crashes.  
https://catalog.data.gov/dataset/motor-vehicle-collisions-crashes

NYC Open Data. Automated Traffic Volume Counts.
https://data.cityofnewyork.us/Transportation/Automated-Traffic-Volume-Counts/7ym2-wayt/about_data

Pandas Documentation.  
https://pandas.pydata.org/docs/

NumPy Documentation.  
https://numpy.org/doc/

Matplotlib Documentation.  
https://matplotlib.org/stable/

SciPy Documentation.  
https://docs.scipy.org/doc/scipy/
