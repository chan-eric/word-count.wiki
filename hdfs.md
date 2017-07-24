hdfs dfs -mkdir -p /user/ericchan/test

hdfs dfs -put file.txt /user/ericchan/test

hdfs dfs -ls /

hdfs dfs -rm -r /folder name

hdfs dfs -text /user/ericchan/test

https://hadoop.apache.org/docs/r2.4.1/hadoop-project-dist/hadoop-common/FileSystemShell.html

working with HDFS but not mapreduce:
https://github.com/spring-projects/spring-hadoop-samples/blob/master/dataset/src/main/java/org/springframework/samples/hadoop/dataset/MyFilesApp.java