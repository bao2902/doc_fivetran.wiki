# Architecture

<img alt="image" src="https://github.com/user-attachments/assets/d8128812-93d0-4f8c-a9da-95b68ab44216" />

# Concepts

## Fivetran Cloud

Fivetran Cloud (commonly referred to simply as Fivetran) is a fully managed, zero-maintenance Data Integration (EL / Extract & Load) platform. It automates the process of extracting data from hundreds of SaaS applications, databases, events, and file stores and loading it directly into modern cloud data warehouses or data lakehouses.
* In the modern ELT (Extract, Load, Transform) data stack, Fivetran handles the E (Extract) and L (Load), while tools like dbt handle the T (Transform) inside target databases like Snowflake, BigQuery, or Databricks.

## Proxy Agent

Proxy Agent is a lightweight software client designed to establish a secure, encrypted tunnel between an on-premises or private network and Fivetran Cloud without requiring you to open inbound firewall ports.

# Prerequisites

## Enable "sa" login in SQL Server

SSMS > Object Explorer > Properties > Security > Server authentication > SQL Server and Windows Authentication mode (Mixed Mode)

SSMS > Object Explorer > Security > Logins > sa > Properties > General > set a strong password

SSMS > Object Explorer > Security > Logins > sa > Properties > Status > Enabled

## Enable TCP/IP in SQL Server

SQL Server Network Configuration > Protocols for MSSQLSERVER > TCP/IP > Enable

## Create table in SQL Server

Create the dimDelivery_OnPremise table for testing.

> CREATE TABLE dbo.dimDelivery_OnPremise (
>              DeliveryKey int IDENTITY(1,1) NOT NULL,
>              Description varchar(100) COLLATE SQL_Latin1_General_CP1_CI_AS NULL,
>              SessionID int NULL,
>              PkgExecutionkey int NULL,
>              CONSTRAINT [PK_dbo.dimDelivery_OnPremise] PRIMARY KEY (DeliveryKey)
> );
> insert into dbo.dimDelivery_OnPremise(Description,SessionID,PkgExecutionKey)
> values ('Delivery 1',1,1),('Delivery 2',2,1),('Delivery 3',2,2)

# Use Fivetran Cloud to load data from On Premise SQL Server to Snowflake

## Create Fivetran Proxy Agent

Account Settings > General > Connection Methods > Proxy Agents > Configure a new proxy agent

1. Make sure you have downloaded the agent
* https://fivetran.com/dashboard/account/downloads
* "C:\Users\baovietnguyen\Downloads\fivetran-6.2.0_49-hub_and_agent-windows-x64-64bit_ga_patch-setup.exe"

2. Name the proxy agent
* Fivetran proxy agent 1
* Generate proxy agent config

3. Download proxy agent configuration file
* Download the following file and keep it in an easily accessible location. You will be prompted to retrieve its contents in a later step.
* Important: This is the only time you can download this file.
* "C:\Users\baovietnguyen\Downloads\config.json"

## Install "fivetran-6.2.0_49-hub_and_agent-windows-x64-64bit_ga_patch-setup.exe"

Proxy Agent Configuration > Proxy Agent Settings:
* copy and paste the content of config.json

Services > Specified user:
* baovietnguyen
* ••••••••

C:\Fivetran\hvr_home
C:\Fivetran\hvr_config
C:\Fivetran\hvr_tmp

After installed, check "Fivetran proxy agent 1" to see "Status" changed from "Offline" to "Online".

<img alt="image" src="https://github.com/user-attachments/assets/406ae2cc-8606-4ad5-b9c0-fcbf5f4812f4" />

Create Snowflake destination

Fivetran > Destinations > Snowflake

* Destination: snowflake_destination
* Host: GWEKWZX-CZ48845.snowflakecomputing.com
* Port: 443
* User: BAO2902
* Database: ELS_SOURCE_SYSTEMS_DB_DEV
* Auth: PASSWORD > ••••••••
* Role (optional): ACCOUNTADMIN
* Table Type: Snowflake Native Tables
* Data is written with Snowflake compute into proprietary format.
* Storage for Unstructured Files (optional): INTERNAL
* Load Virtual Warehouses: Default Virtual Warehouse > COMPUTE_WH
* Data Processing Location: US
* Time zone: Pacific Standard Time PST (UTC -08)

Connection tests:
* Host Connection
* Validate Passphrase
* Default Warehouse Test
* Database Connection
* Validate Internal Stage Access Test
* Permission Test
* All connection tests passed!

## Add connection to On-Premise SQL Server

Connections > Add connection

* Connection name: The destination schema prefix is also the name of this connection.
* Destination: snowflake_destination
* Database host: localhost
* Database port: 1433
* Connection method: Connect via Proxy Agent
* Proxy agents: Fivetran proxy agent 1

Networking tests
* Networking input validation
* Skipping test - this connection doesn't use SSH tunneling
* Proxy agent status
* Connecting to host

SQL Server database
* Database: DataWarehouse
* User: sa
* Password: ••••••••

Confirm TLS Certificate
* Fivetran has fetched the TLS certificates for this source but was unable to verify the certificate chain back to a trusted root authority. Please confirm with your DBA which certificate in the chain should be trusted.
* Select the trusted certificate below. Note: we will automatically trust all end certificates issued by this trusted certificate.
* CN=SSL_Self_Signed_Fallback
* Public key for CN=SSL_Self_Signed_Fallback:
* Sun RSA public key, 3072 bits params: null modulus: 5344051128824207699401631690722241287374352660708941399054387036606772408730519218480004639840863320849995777706042110609232778895566335456052629519702374597936749891136708046893350494998899119755552019107700464703473512926071435570802267524956579666326350068614336752474517529555930358132755471926948980668910571403423176896245595642169571983651680085553003626166224085267329881876050266545157218168870079288384839207505645872071661278006167272520135066421604988804193772957847542052404260387017609578065843287256018349984802104808472636565492467591086470906582148971465934296266046867644838530686011369185556116169117243471815317657013475604287858563627205856296672637581619682899154961298340235224423829412567722476333371802461208863648025628482455485571490506948899088190471767202262257276094608949863097773235840510631378650891007234149097381029503582364561564139402651302976854846956864894828275867799907041391135518357 public exponent: 65537
* SHA-1: b7a95f402289a287a6fa93b1c91e31e85bfe88d0
* SHA-256: ea43de882f61ba47c36c923d632020be9d355a28ff1adcb841aea18a6ef086f1

All tests passed
* Proceed to the next step

Replication Method
* Detect Changes via Fivetran Teleport Sync

Connection tests:
* Validating form input
* Determining if Proxy Agent is connected
* Checking Host connectivity
* Connecting to database
* Validating replication config
* Validating TLS version
* All connection tests passed!
* Proxy agent connected

## Sync connection and check Snowflake

<img alt="image" src="https://github.com/user-attachments/assets/5b4b4651-669b-4930-a117-42d54a15f0f1" />


