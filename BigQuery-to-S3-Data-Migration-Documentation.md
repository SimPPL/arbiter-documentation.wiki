## Introduction
This guide provides step-by-step instructions on how to migrate data from BigQuery to S3. It covers setting up the necessary credentials, storing them securely in AWS Secrets Manager, creating an AWS Glue connection, and using AWS Glue to create a transfer job. The guide also includes details on customizing the transfer script and provides a link to a video resource for further assistance.

⚠️ **Steps 3 to 29 are a one-time setup process.**

## Table of Contents
- [Navigation to Project on GCP](#navigation-to-project-on-gcp)
- [Service Account Creation on GCP](#service-account-creation-on-gcp)
- [Adding Secret to AWS](#adding-secret-to-aws)
- [Connection Creation on AWS Glue](#connection-creation-on-aws-glue)
- [Data Migration using AWS Glue](#data-migration-using-aws-glue)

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
**Step 20:** Click "Data connections"  
**Step 21:** Click "Create connection"  
**Step 22:** Find "Google BigQuery" in the Data Sources  
**Step 23:** Click "Next"  
**Step 24:** Click "Choose one secret" to choose an AWS Secret  
**Step 25:** Choose the secret previously created by you  
**Step 26:** Click "Next"  
**Step 27:** Add a Name and Description for your new connection  
**Step 28:** Click "Next"  
**Step 29:** Click "Create connection"  

### Data Migration using AWS Glue
**Step 30:** Search for & click "AWS Glue"  
**Step 31:** Go to "ETL jobs"  
**Step 32:** You can create a custom transfer job using "Visual ETL" or "Script editor"  
**Step 33:** Under 'Your Jobs', click on "truthsocial_data-transfer"  
This is a script already created for migration. Few parameters need to be changed in the created script based on the dataset or table to be transferred. **Following steps will demonstrate this in detail.**  
**Step 34:** Edit 'connectionName' for the GoogleBigQuery node, if you created a new connection  
**Step 35:** Navigate to the Google Cloud Console  
**Step 36:** Search and open "BigQuery"  
**Step 37:** Click on the project name shown at the top  
**Step 38:** Copy the parent project ID for 'JournalismAI Parrot' project  
The parent project ID is "infinite-rope-363317" in our case.  
**Step 39:** Paste the copied ID in the "parentProject" field in the script on AWS  
**Step 40:** Go back to GCP & copy the name of the dataset to be transferred  
Here "bluesky_social" is the dataset name.  
**Step 41:** Paste the dataset's name under 'connection_options' for the BiqQuery Node in the AWS Glue Script  
**Step 42:** Paste the dataset's name under 'connection_options' for the S3 Node in the AWS Glue Script  
The folder structure depicted is that of the S3 bucket, in the manner which is currently being followed. The path can be customized as required.  
**Step 43:** On GCP, copy the table names under the dataset to be transferred  
Here "blocks", "follows", etc. are the table names.  
**Step 44:** Paste copied table names into the "table_names" array  
**Step 45:** Click "Save"  
**Step 46:** Click "Run"  
**Step 47:** Click "Run details" to view the logs of the running job