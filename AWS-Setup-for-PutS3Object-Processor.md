# AWS Setup

Perform the following step to create an S3 bucket and create credentials to be used with NiFi.

## S3

Instructions to create a bucket for data.

* Go to [AWS S3 console](https://s3.console.aws.amazon.com/s3/)
* Click "Create Bucket"
* Enter a bucket name (Remember this for later)
* Click through to create the bucket

## NiFi Programmatic Access to S3

Instructions to create credentials for NiFi access to S3.

* Go to [AWS IAM console](https://console.aws.amazon.com/iam/home#/users)
* Click "Add user"
* Add a user name such as "NiFi Programmatic Access" and check "Programmatic access"
* Click "Next: Permissions"
* Click "Create Group"
  * Enter a group name such as "NiFi_S3"
  * Search for "S3" and select "AmazonS3FullAccess"
* Click though and create the user
* **Download the credentials because they will not be accessible again!**

## Add Credentials to NiFi

* Double click on the PutS3Object
* Select Prioerties
* Enter the following
  * Bucket: the name of the bucket created above
  * Access Key ID: The AWS secret access key created above
  * Secret Access Key: The AWS secret access key created above


#### References

1. [Moving Data to S3 with Apache NiFi](https://cloudacademy.com/blog/moving-data-to-s3-with-apache-nifi/)
2. [Multiple Twitter Streams with term filtering in NiFi](https://community.cloudera.com/t5/Community-Articles/Creating-a-Process-Group-for-Twitter-Data-in-NiFi/ta-p/247604)