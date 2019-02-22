## Twitter Data Analysis

**Project Objective:**

Our main objective is to develop a system which stores, analyze and visualize the twitter's tweets. We have divided this project into 3 phases.

**Team Members:**

Dharani Muli (16286306)

Neha Navgale (16286910)

Naveena Madepally (16280573)

## Phase-1

1. Collect Tweets using Twitter’s Streaming APIs (around 100K Tweets)
2. Extracting Hashtags and URLs from the tweets.
3. Running WordCount program using Apache Hadoop and Apache Spark on extracted HashTags and URLs.
4. Should collect the log files and output from Hadoop

**Pre-requisites:**

Install and setup:
1. Hadoop
2. Spark
3. Python

**Steps to be followed for word count using Hadoop:**

1. Imported around 250K tweets from twitter streaming API using tweepy library (Refer file with filename “getTweets.py” for python code).
2. Extracted Urls and hashtags from the collected tweets data and stored in text file(extractedHashtags.tx and extractedURLs.txt) (Refer file with filename “parseTweets.py” for python code).
3. Navigate to hadoop directory and run below commands to start hadoop: start-dfs-sh
4. start-yarn-sh
5. jps
6. Pushed local text file to hdfs.
   Copy form local to hadoop: **hdfs dfs -copyFromLocal <localsrc> <hdfsdes>
7. Used below command and jar to count the words in both the files 
   hadoop jar share/hadoop/mapreduce/hadoop-mapreduce-examples-2.8.1.jar wordcount <hdfsinputfilepath>
   <hdfsoutoutfilepath>

**Steps to be followed for word count using Spark:**
1. Pushed extracted hashtags and URLS files to hdfs

![InputFiles](https://github.com/NehaNavgale/TwitterDataAnalysis/blob/master/Phase-1/Screenshots/input_files_onHDFS.png)

2. Run below code on Scala

![ScalaCode](https://github.com/NehaNavgale/TwitterDataAnalysis/blob/master/Phase-1/Screenshots/scala_code.png)

3. Output folders are generated along with output files with word count inside it
![Output folder](https://github.com/NehaNavgale/TwitterDataAnalysis/blob/master/Phase-1/Screenshots/OutputFolders.png)

![URLCount](https://github.com/NehaNavgale/TwitterDataAnalysis/blob/master/Phase-1/Screenshots/URLsCountFile.png)

![Hashtag count](https://github.com/NehaNavgale/TwitterDataAnalysis/blob/master/Phase-1/Screenshots/hashtagsCountFile.png)
