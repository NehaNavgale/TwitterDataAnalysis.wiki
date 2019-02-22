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

a. Hadoop

b. Spark

c. Python


**Steps to be followed for Hadoop tweets count:**

1. We have used python language and tweepy library for extracting tweets from twitter API. (command used to install tweepy is “pip install tweepy” (Refer file with filename “sample.py” for python code). 
               Command to run python code: python <sample.py>
2. We have extracted Urls and hashtags from the collected tweets data (Refer file with filename “sample.py” for python code).
3. Later we pushed this input file from local to Hadoop file system using below command.
Copy form local to hadoop: hdfs dfs -copyFromLocal <localsrc> <hdfsdes>
7. Now we should run “WordCount” to get the output file with word count. For this we have used already existing mapreduce wordwount code under Hadoop, refer below command for the same:
a. hadoop jar share/hadoop/mapreduce/hadoop-mapreduce-examples-2.8.1.jar wordcount <hdfsinputfilepath> <hdfsoutoutfilepath>
8. We have GUI where we can view what are all things internally happening inside Hadoop and to access that connect to your localhost port
a. You can view your port number under “core.txt”.
b. To make this port up and running first we need to start Hadoop which will help us to start NameNode, DataNode, SecondayNameNode, ResourceManager and NodeManager using below commands:
1. start-dfs-sh
2. start-yarn-sh
3. jps
c. For me it is “localhost:50070” and now your turn!!

**Steps to be followed for Spark tweets count:**
 Write for spark

