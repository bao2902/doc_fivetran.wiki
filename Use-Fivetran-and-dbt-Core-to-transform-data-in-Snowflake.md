# Architecture

<img alt="image" src="https://github.com/user-attachments/assets/e3347daf-4e28-4ec8-ac93-878f210c9d7b" />

# Concepts

## dbt Core

dbt Core is an open-source, command-line tool (CLI) that enables data engineers and analysts to transform data inside their data warehouse using simple SQL SELECT statements and Jinja templating.
* It forms the backbone of the Transform (T) step in modern ELT (Extract, Load, Transform) data pipelines. Instead of moving data out of the warehouse to transform it, dbt Core compiles SQL models and executes the transformation directly inside high-performance warehouses like Snowflake, BigQuery, Databricks, or Redshift.

## GitHub Deploy Key

GitHub Deploy Key is an SSH authentication key stored directly within a single GitHub repository rather than attached to a personal user account. It grants an external server, CI/CD runner, or deployment environment read (or read/write) access to that specific repository over SSH.

# Prerequisites

## Create dbt project in GitHub

[nguyenvietb-kms/dbt_project](https://github.com/nguyenvietb-kms/dbt_project)

<img alt="image" src="https://github.com/user-attachments/assets/89f41158-7565-4967-97bc-794d31a53b68" />

## Create profile to connect Snowflake

[nguyenvietb-kms/dbt_project](https://github.com/nguyenvietb-kms/dbt_project)

profiles.yml

# Use Fivetran and dbt Core to transform data in Snowflake

## Add dbt Core project

Transformations > Manage projects > Add project

* Select a destination: snowflake_destination > Select
* Add project: dbt Core > Connect project
* dbt Transformations
* Destination: snowflake_destination

Grant Fivetran access to your Git repository
* Copy the public key and follow the instructions for your Git provider below to grant SSH access to your repository.
* Public Key: ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQDfCioeidEuU••••••••••••••• nguyenvietbao2902@gmail.com

## Create GitHub Deploy Key

https://github.com/nguyenvietb-kms/dbt_project

Settings > Deploy keys > Add deploy key

* Title: dbt Core
* Key: ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQDfCioeidEu••••••••••••••• nguyenvietbao2902@gmail.com

## Continue adding dbt Core project

Finish Fivetran configuration
* Now that you’ve granted access to your repository, fill in the fields below to finish your Fivetran configuration.
* Repository URL: git@github.com:nguyenvietb-kms/dbt_project.git
* Repository must contain dbt_project.yml file.
* Connection Method: Connect directly
* Default Schema Name: dbt_schema
* Automatically use latest patch version: enable
* dbt Core Version: 1.12 (1.12.5)
* Automatically run dbt deps: enable
* Git branch: main
* Default target: Default target
* Save and Test

Connection tests:
* Validate credentials
* Validate environment variables
* Connect to repository
* All connection tests passed!

## Create job

Transformations > Manage projects > dbt Core > Create job

Schedule dbt Core models
* Select a model from your connected dbt Core project and create a schedule.
* dbt project: git@github.com:nguyenvietb-kms/dbt_project.git
* Create job name job_1
* Enter dbt Command: dbt build
* Select Schedule type: Integrated
* Select trigger connections: src_nhe_insights

## Create dbt model

[nguyenvietb-kms/dbt_project](https://github.com/nguyenvietb-kms/dbt_project)

**models\marts\dimDelivery_DBT_FiveTran.sql**

> {{ config(materialized='table') }}

>   with source_data as (
>       select 
>         "DeliveryKey" as delivery_key,
>         "Description" as description,
>         "SessionID" as session_id,
>         "PkgExecutionkey" as pkg_execution_key,
>         upper("Description") as new_description
>       from ELS_FIVETRAN_TRIALS_PROD_DB."dbo"."dimDelivery"
>   )

>   select *
>   from source_data

## Run job and check Snowflake

Check Snowflake to see the “DIMDELIVERY_DBT_FIVETRAN” table created. The table is the same name as the “dimDelivery_DBT_FiveTran.sql” dbt model above.

![image](https://github.com/user-attachments/assets/7a5add45-00be-43c7-9327-3eca338a4269)
