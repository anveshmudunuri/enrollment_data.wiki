> # Data Ingestion Pipeline with AWS Lambda to S3 and to Snowflake
## Overview
 This repository contains a serverless data ingestion pipeline that leverages AWS Lambda to ingest data from API response to S3 and load it into a Snowflake data warehouse. 

1. Using requests library to fetch data from enrollment API.
2. Using boto3 library to push csv files to S3.
3. Create External Stage to AWS S3 in Snowflake.
4. Create File Format in Snowflake.
5. Create table to hold the data from S3 in snowflake.
6. Create Snowpipe in Snowflake to read data from External Stage (S3).







