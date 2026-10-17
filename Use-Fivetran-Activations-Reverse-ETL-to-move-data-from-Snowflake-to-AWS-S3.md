# Architecture

<img alt="image" src="https://github.com/user-attachments/assets/c21b8fb9-5435-47f7-8b4b-28318abb5ff1" />

# Concepts

## Activations

Activations (often referred to as Reverse ETL in the data industry) is Fivetran's feature set for taking transformed, clean data out of your data warehouse (like Snowflake, BigQuery, or Databricks) and pushing it back into operational business tools like Salesforce, Hubspot, Marketo, Zendesk, or Google Ads.
* While standard Fivetran connectors move data into your warehouse (Extract $\rightarrow$ Load), Activations moves data out of your warehouse back into the systems business teams use daily (Operationalize).

<img alt="image" src="https://github.com/user-attachments/assets/ff3be2cb-0a4d-4700-b380-dc9b4708eff8" />

## Dataset

Dataset is the pre-configured set of data from your data warehouse (e.g., Snowflake) that you define as the source payload to be pushed into an operational business application (e.g., Salesforce, HubSpot, or Google Ads).
* Instead of sending raw tables directly to an operational app, a Dataset acts as the structured, curated bridge between your warehouse model and the destination API.

<img alt="image" src="https://github.com/user-attachments/assets/b455dcea-7b96-4137-91df-bde6bc963248" />

# Option 1: Use Fivetran Activations Reverse ETL to move data from Snowflake to AWS S3

## Create Snowflake Activation Source

Activations > Activation Sources > New Activation Source

STEP 1 Select a Sync Engine
* Basic

STEP 2 Configure Credentials
* Name: Snowflake
* Snowflake Account Name: GWEKWZX-CZ48845
* Query Execution Warehouse: COMPUTE_WH
* User: dbt_service_user
* Use Keypair Authentication (Advanced)
* Private Key: ••••••••

STEP 3 Configure Advanced Settings
* Default Database Name (Optional): blank
* Default Schema Name (Optional): blank

STEP 4 Configure Processing Region and Storage Backend
* Data Processing Location: US
* Fivetran Processing Cloud Provider: AWS
* AWS Region: us-east-1
* General object storage backend: Fivetran-managed storage

Test Connectivity
* Test network connectivity
* Test warehouse credentials
* Load tables
* Test storage backend

## Create S3 Activation Destination

Activations > Activation Destinations > New Activation Destination

* Name: S3
* Access key ID: ••••••••••••••••••••
* Secret key: ••••••••••••••••••••••••••••••••••••••••
* Bucket name: bucket29022902
* AWS Region: us-east-1
* Prefix (Source Only): fivetran
* CSV Processing Mode (Source Only): merge_all

Test Connectivity
* Verify service connectivity
* Load objects

## Create Activation Sync

Activations > Activation Syncs > New Activation Sync

Select an Activation Source: Any Warehouse Table
* Connection: Snowflake
* Database: ELS_FIVETRAN_TRIALS_PROD_DB
* Schema: DBT_SCHEMA
* Table: DIMDELIVERY_DBT_FIVETRAN

Select an Activation Destination: S3
* File Path: s3://bucket29022902/fivetran/snowflake/DIMDELIVERY_DBT_FIVETRAN_%m-%d-%y.parquet
* Select a Sync Behavior: Update or Create
* Advanced Configuration: Parquet
Select a Sync Key
* Choose a column in ELS_FIVETRAN_TRIALS_PROD_DB.DBT_SCHEMA.DIMDELIVERY_DBT_FIVETRAN: DELIVERY_KEY
* Choose how destination columns are ordered: Alphabetical
Set Up S3 Field Mappings
* Sync All Columns

## Run Sync and check S3

<img alt="image" src="https://github.com/user-attachments/assets/96aee322-0c13-4722-90ad-587d7da81a8c" />

# Option 2: Use Fivetran Activations and Datasets to move data from Snowflake to AWS S3

## Create Dataset

Activations > Datasets > New Dataset > dataset-1

* Source: Snowflake
* SQL Query:
> SELECT delivery_key, description, session_id, pkg_execution_key,
> lower(description) new_description
> FROM "ELS_FIVETRAN_TRIALS_PROD_DB"."DBT_SCHEMA"."DIMDELIVERY_DBT_FIVETRAN"
* Type: Generic
* Resource ID: dataset:dataset-1

## Create Activation Sync

Activations > Activation Syncs > New Activation Sync

Select an Activation Source: Existing Dataset
* Connection: Snowflake
* Source: dataset_1

Select an Activation Destination: S3
* File Path: s3://bucket29022902/fivetran/snowflake/DIMDELIVERY_DBT_FIVETRAN_DATASET_%m-%d-%y.parquet
* Select a Sync Behavior: Update or Create
* Advanced Configuration: Parquet
Select a Sync Key
* Choose a column in dataset_1: DELIVERY_KEY
* Choose how destination columns are ordered: Alphabetical
Set Up S3 Field Mappings
* Sync All Columns

## Run Sync and check S3

<img alt="image" src="https://github.com/user-attachments/assets/98f20501-5b61-4fb9-b64a-391d0587cd3c" />




