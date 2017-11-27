AWS Elastmic Map Reduce (EMR) is a great tool for quickly setting up Spark clusters.  This is not an exhaustive guide to EMR (there are plenty of sites out there for that).  Rather it is a quick guide and a set of recommendations.

1. Set up an EC2 private/public key. (Skip if you already have one.)
*  [Create an SSH Key](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html)
2. Go to the EMR page and click Create cluster
3. Use the following settings:
  * Name your cluster
  * Set Launch mode to Cluster
  * **Set the Applications to Spark**
  * Hardware configuration.
  * Set up your EC2 key pair.
4. To get access to Zeppelin you need to configure port forwarding.
  * Details can be found [here:](http://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-web-interfaces.html)

### Additional Reading
[Intro to Amazon EMR](http://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-gs.html)

### Next Steps
[Configure Zeppelin](https://github.com/nielsenbe/Spark-Wiki-Parser/wiki/EMR---Configure-Zeppelin)