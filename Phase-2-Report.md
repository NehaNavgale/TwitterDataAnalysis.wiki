# Twitter Data Analysis

**Project Objective:**

1. To collect tweets related to Avengers.
2. To analyze the collected tweets and develop interesting analysis on them using Spark SQL.
3. Create Visualizations on the analysis done.


**Team Members:**

Dharani Muli (16286306)

Neha Navgale (16286910)

Naveena Madepally (16280573)

**Install and setup:**

Hadoop
Spark
Python

**Design and Implementation **

**Backend**

1. Designed Python Flask application and used tweepy library to fetch Tweets (approx. 50K) from Twitter’s Streaming APIs. We have fetched tweets for **Avengers**.
2. Performed analysis on Tweets data and came up with 10 queries to extract meaningful information from tweets.
3. Used pyspark library to create tweets view in Spark SQL, execute queries on view and generated the output.
4. Implemented apis for each query and deployed in Heroku.
5. Output is sent in json format to Angular 7 frontend application to draw visualization.

**Frontend**

1. Designed Angular 7 application to visualize all the executed queries.
2. Used am4charts library to draw different graphs.

**Testing**

1. Performed Unit testing on both Frontend and backend application.
2. Performed integration testing of frontend and backend.

## Queries

**1. Number of tweets for Avengers from each location**

![](https://github.com/NehaNavgale/TwitterDataAnalysis/blob/master/Phase-2/Screenshots/Query/query1.png)

![](https://github.com/NehaNavgale/TwitterDataAnalysis/blob/master/Phase-2/Screenshots/Visualization/query1.PNG)

**2. Number of Tweets for each Avenger Movie **

![](https://github.com/NehaNavgale/TwitterDataAnalysis/blob/master/Phase-2/Screenshots/Query/query2.png)

![](https://github.com/NehaNavgale/TwitterDataAnalysis/blob/master/Phase-2/Screenshots/Visualization/query8.PNG)

**3. Number of tweets for each characters of Avengers**

![](https://github.com/NehaNavgale/TwitterDataAnalysis/blob/master/Phase-2/Screenshots/Query/query3.png)

![](https://github.com/NehaNavgale/TwitterDataAnalysis/blob/master/Phase-2/Screenshots/Visualization/query2.PNG)

**4. Number of tweets posted from device**

![](https://github.com/NehaNavgale/TwitterDataAnalysis/blob/master/Phase-2/Screenshots/Query/query4.png)

![](https://github.com/NehaNavgale/TwitterDataAnalysis/blob/master/Phase-2/Screenshots/Visualization/query7.PNG)

**5. Number of tweets in each language**

![](https://github.com/NehaNavgale/TwitterDataAnalysis/blob/master/Phase-2/Screenshots/Query/query5.png)

![](https://github.com/NehaNavgale/TwitterDataAnalysis/blob/master/Phase-2/Screenshots/Visualization/query6.PNG)

**6. Trend of tweets over the years**

![](https://github.com/NehaNavgale/TwitterDataAnalysis/blob/master/Phase-2/Screenshots/Query/query6.png)

![](https://github.com/NehaNavgale/TwitterDataAnalysis/blob/master/Phase-2/Screenshots/Visualization/query5.PNG)

**7. Sentiment Analysis on Avengers**

![](https://github.com/NehaNavgale/TwitterDataAnalysis/blob/master/Phase-2/Screenshots/Query/query7.png)

![](https://github.com/NehaNavgale/TwitterDataAnalysis/blob/master/Phase-2/Screenshots/Visualization/query4.PNG)

**8. Hashtags used for Avengers**

![](https://github.com/NehaNavgale/TwitterDataAnalysis/blob/master/Phase-2/Screenshots/Query/query8.png)

![](https://github.com/NehaNavgale/TwitterDataAnalysis/blob/master/Phase-2/Screenshots/Visualization/query3.PNG)

**9. Number of tweets for Avengers: End Game from different Locations**

![](https://github.com/NehaNavgale/TwitterDataAnalysis/blob/master/Phase-2/Screenshots/Query/query9.png)

![](https://github.com/NehaNavgale/TwitterDataAnalysis/blob/master/Phase-2/Screenshots/Visualization/query9.png)

**10. Number of tweets before and after the release of Avengers: End Game**

![](https://github.com/NehaNavgale/TwitterDataAnalysis/blob/master/Phase-2/Screenshots/Query/query10.png)

![](https://github.com/NehaNavgale/TwitterDataAnalysis/blob/master/Phase-2/Screenshots/Visualization/query10.PNG)

