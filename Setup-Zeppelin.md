**Due to the early alpha nature of this client, some extra configuration of Zeppelin is needed.  Once this project's JAR is in a proper repository this will be easier.**

The SparkWikiParser.jar needs to be copied to the head node of the Spark Cluster.  For example if you are working in AWS then you would need to SSH into the head node and then run this command:

`sudo mkdir /usr/jar`

`sudo aws s3 cp s3://{YourBucketName}/SparkWikiParser.jar /usr/jar/SparkWikiParser.jar`

Once the jar has been loaded then it Zeppelin needs to be made aware of it.  Go to the Interpreter settings. (Click on the name in the top right hand corner.)  Go to the Spark settings.  Click edit.  Add these dependencies.

com.databricks:spark-xml_2.11:0.4.1

org.sweble.wikitext:swc-engine:3.1.6

/usr/jar/SparkWikiParser.jar