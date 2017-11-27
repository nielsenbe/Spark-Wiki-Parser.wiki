**Due to the early alpha nature of this client, some extra configuration of Zeppelin is needed.  Once this project's JAR is in a proper repository this will be easier.**

The SparkWikiParser.jar needs to be copied to the head node of the Spark Cluster.  The easiest way to do this is to SSH into the head node and run this command:

`sudo mkdir /usr/jar`

`sudo aws s3 cp s3://{YourBucketName}/SparkWikiParser.jar /usr/jar/SparkWikiParser.jar`

On the interpreter page, edit the Spark interpreter and add the following dependencies:

com.databricks:spark-xml_2.11:0.4.1

org.sweble.wikitext:swc-engine:3.1.6

org.sweble.wikitext:swc-parser-lazy:3.1.6

/usr/jar/SparkWikiParser.jar