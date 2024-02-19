## Introduction
This guide provides step-by-step instructions on how to migrate data from BigQuery to S3. It covers setting up the necessary credentials, storing them securely in AWS Secrets Manager, creating an AWS Glue connection, and using AWS Glue to create a transfer job. The guide also includes details on customizing the transfer script and provides a link to a video resource for further assistance.

⚠️ **Steps 3 to 29 are a one-time setup process.**

## Table of Contents
- [Navigation to Project on GCP](#navigation-to-project-on-gcp)
- [Service Account Creation on GCP](#service-account-creation-on-gcp)
- [Adding Secret to AWS](#adding-secret-to-aws)
- [Connection Creation on AWS Glue](#connection-creation-on-aws-glue)
- [Data Migration using AWS Glue](#data-migration-using-aws-glue)
- [Resources](#resources)

## Step-by-Step Guide

### Navigation to Project on GCP
**Step 1:** Navigate to [Google Cloud Console](https://console.cloud.google.com/) & login

**Step 2:** Switch to 'JournalismAI Parrot' project

![BigQuery to S3 Data Migration Documentation - Step 2](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/b4afc91e-0e83-4ebd-870f-4555d85cb080)

### Service Account Creation on GCP
⚠️ Service Account on GCP & Secret on AWS have already been created for Arbiter Data Migration. Can skip to **Step 30**. 
 
**Step 3:** Click "IAM & Admin"

![BigQuery to S3 Data Migration - Step 3](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/49bb6d98-993e-40d1-acb0-fa99eb0876e0)

**Step 4:** Create a service account with BigQuery access & store the JSON credentials file

![BigQuery to S3 Data Migration - Step 4](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/2ed88d5d-db8b-4d9f-afed-1fa20eb0f32b)

**Step 5:** Copy the contents of this file  
This is an example of the JSON credentials file.

![BigQuery to S3 Data Migration - Step 5](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/93a4a63b-0904-46fd-b9ca-979b8d467f23)

**Step 6:** Navigate to [https://toolbox.googleapps.com/apps/encode_decode](https://toolbox.googleapps.com/apps/encode_decode) & paste the contents of the file. Convert it to Base64 format.

![BigQuery to S3 Data Migration - Step 6](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/8e61dc86-341b-4759-b311-36f24920680b)

**Step 7:** Save the Base64 output for further use
This is an example of such an output.

![BigQuery to S3 Data Migration - Step 7](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/f5f7c42b-7a3e-4ae0-94b7-0e5a3def4692)

### Adding Secret to AWS
⚠️ We have already created a "Big_Query_Service_Account_Key" for data migration.
  
**Step 8:** Navigate to [AWS Console](https://aws.amazon.com/console/) & login

**Step 9:** Search for and open "Secrets Manager"  

![BigQuery to S3 Data Migration - Step 10](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/32372ad8-a580-4111-a791-5a1b220d54f9)

**Step 10:** Click "Store a new secret"  

![BigQuery to S3 Data Migration - Step 10](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/d224e0a1-a5f7-450d-9013-01c051412e72)

**Step 11:** Click "Other type of secret"  

![BigQuery to S3 Data Migration - Step 11](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/76471921-6997-4249-9694-2dfcf4deba90)

**Step 12:** Click on the text field under 'Key/value pairs' under 'key/value' tab & type "credentials"  

![BigQuery to S3 Data Migration - Step 12](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/9376e6ef-dcdc-47eb-a0d6-8b540fd0f1c1)

**Step 13:** Paste the base64 output from Step 7  

![BigQuery to S3 Data Migration - Step 13](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/00cd39ae-d0b7-401b-81b7-fd9187a358dd)

**Step 14:** Click "Next"  

![BigQuery to S3 Data Migration - Step 14](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/6eb221b8-bead-4e07-b29e-b9a67d021906)

**Step 15:** Click the "Secret name" field & name the secret appropriately  

![BigQuery to S3 Data Migration - Step 15](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/25d6ef73-7995-4205-a2c5-63eeb624a33b)

**Step 16:** Click "Next"  

![BigQuery to S3 Data Migration - Step 16](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/52cec7d8-fa6f-4f99-8564-ec706f4a21fb)

**Step 17:** Click "Next" again on the next page  

![BigQuery to S3 Data Migration - Step 17](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/583c9aaa-9911-40f1-8bb7-9fa91357ffc9)

**Step 18:** Click "Store"  

![BigQuery to S3 Data Migration - Step 18](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/2067a7f6-c889-4414-af22-fd680bf319e2)


### Connection Creation on AWS Glue
**Step 19:** On AWS Console, search for & open "AWS Glue"  

![BigQuery to S3 Data Migration - Step 19](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/e86e4077-2b08-4708-a6f9-0f9fe77964ea)

**Step 20:** Click "Data connections"  

![BigQuery to S3 Data Migration - Step 20](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/0b975525-737e-47a6-95b6-95e4a58e4a57)

**Step 21:** Click "Create connection" 
 
![BigQuery to S3 Data Migration - Step 21](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/8b9521fb-ae47-4073-a8f9-cc07a708c414)

**Step 22:** Find "Google BigQuery" in the Data Sources  

![BigQuery to S3 Data Migration - Step 22](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/b7741b4c-65b2-4c6b-bdfb-369f7c4fff3a)

**Step 23:** Click "Next"  

![BigQuery to S3 Data Migration - Step 23](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/ab5e304a-48f1-4b78-b8db-16a57bb8eebe)

**Step 24:** Click "Choose one secret" to choose an AWS Secret 

 
![BigQuery to S3 Data Migration - Step 24](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/60d9e37a-81a8-4c0e-ada3-5fb6c3cb9412)

**Step 25:** Choose the secret previously created by you  
Here, we use the "Big_Query_Service_Account_Key" secret created for data migration.

![BigQuery to S3 Data Migration - Step 25](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/3b4015de-0b18-4468-9f77-d384a257742e)

**Step 26:** Click "Next"  

![BigQuery to S3 Data Migration - Step 26](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/601e6ca1-3ac8-4cbe-aff9-3f962c316705)

**Step 27:** Add a Name and Description for your new connection  

![BigQuery to S3 Data Migration - Step 27](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/21b9d14a-b629-4ad7-9340-1866e74c84e5)

**Step 28:** Click "Next"  

![BigQuery to S3 Data Migration - Step 28](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/597838fd-661a-44c5-94db-a0fd92734bd9)

**Step 29:** Click "Create connection"  

![BigQuery to S3 Data Migration - Step 29](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/ca21f278-ccab-40c3-8f82-5a246ea15a95)

### Data Migration using AWS Glue
**Step 30:** Search for & click "AWS Glue"  

![BigQuery to S3 Data Migration - Step 30](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/f968960a-a633-4a81-8dcf-0520f8a8b3bd)

**Step 31:** Go to "ETL jobs"  

![BigQuery to S3 Data Migration - Step 31](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/791fe628-957c-4ddb-b0b6-5b03baa9e411)

**Step 32:** You can create a custom transfer job using "Visual ETL" or "Script editor"  

![BigQuery to S3 Data Migration - Step 32a](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/67a7760f-f8df-4208-8677-ec32b21df80c)
![BigQuery to S3 Data Migration - Step 32b](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/a6293bd4-5dcd-44c5-96a0-008a72339fdc)


**Step 33:** Under 'Your Jobs', click on "truthsocial_data-transfer"  
This is a script already created for migration. Few parameters need to be changed in the created script based on the dataset or table to be transferred. **Following steps will demonstrate this in detail.**  

![BigQuery to S3 Data Migration - Step 33](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/19c572a2-07eb-43d2-85ac-4f9dd0e3b875)

**Step 34:** Edit 'connectionName' for the GoogleBigQuery node, if you created a new connection
Else, let it be 'Big Query Connection' as shown.

![BigQuery to S3 Data Migration - Step 34](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/627d9b56-0f7c-4f78-9cbf-1a09eed6075e)

**Step 35:** Navigate to the Google Cloud Console  

![BigQuery to S3 Data Migration - Step 35](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/e3bccea8-9b05-4327-9261-4f9fb73ca0f0)

**Step 36:** Search and open "BigQuery"  

![BigQuery to S3 Data Migration - Step 36](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/b061fad8-d27b-4739-ac14-88c6d50826ca)

**Step 37:** Click on the project name shown at the top 
 
![BigQuery to S3 Data Migration - Step 37](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/7ac0ec18-44dd-43a9-822b-e9711d86b9c6)

**Step 38:** Copy the parent project ID for 'JournalismAI Parrot' project  
The parent project ID is "infinite-rope-363317" in our case.  

![BigQuery to S3 Data Migration - Step 38](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/9905c35e-d82a-478d-8757-22762e7071ba)

**Step 39:** Paste the copied ID in the "parentProject" field in the script on AWS 

![BigQuery to S3 Data Migration - Step 39](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/b95c2a04-fb00-4e44-b048-c071c41a839f)

**Step 40:** Go back to GCP & copy the name of the dataset to be transferred  
Here "bluesky_social" is the dataset name.  

![BigQuery to S3 Data Migration - Step 40](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/1a38c7af-b75b-4512-859e-a21b6f5629b0)

**Step 41:** Paste the dataset's name under 'connection_options' for the BiqQuery Node in the AWS Glue Script
  
![BigQuery to S3 Data Migration - Step 41](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/ab84cf0c-460c-4df2-895f-332f9bc46573)

**Step 42:** Paste the dataset's name under 'connection_options' for the S3 Node in the AWS Glue Script  
The folder structure depicted is that of the S3 bucket, in the manner which is currently being followed. The path can be customized as required.  

![BigQuery to S3 Data Migration - Step 42](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/a5895194-d7e4-47b5-a2b3-09098a1fdda1)

**Step 43:** On GCP, copy the table names under the dataset to be transferred  
Here "blocks", "follows", etc. are the table names.  

![BigQuery to S3 Data Migration - Step 43](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/aaa63ecc-9cd5-4abd-b5f4-25b22c11d843)

**Step 44:** Paste copied table names into the "table_names" array  

![BigQuery to S3 Data Migration - Step 44](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/4fb83d2d-7471-49dc-877e-adb97314d9b9)

**Step 45:** Click "Save"  

![BigQuery to S3 Data Migration - Step 45](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/aba6aa5c-0f05-450e-b484-be42724fc4c1)

**Step 46:** Click "Run"  

![BigQuery to S3 Data Migration - Step 46](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/82b48af7-0323-4d57-bb50-934b090fe993)

**Step 47:** Click "Run details" to view the logs of the running job

![BigQuery to S3 Data Migration - Step 47](https://github.com/SimPPL/arbiter-project-tracking/assets/66885378/fcff5d34-2a4c-401d-9bf4-fee9d170ea3b)

## Resources
- [Transfer Data from BigQuery to S3 with AWS Glue on YouTube](https://youtu.be/vJbkine2vEU?si=qcBorHs-jQZleBIV)

**PDF of Scribe Documentation of the above steps**:
[BigQuery to S3 Data Migration Documentation.pdf](https://github.com/SimPPL/arbiter-project-tracking/files/14331455/BigQuerytoS3DataMigrationDocumentation.pdf)