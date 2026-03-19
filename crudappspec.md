# MY CRUD App

My CRUD app manages requests that reach out to other teams to retrieve data and delivers an artifact containing results.


## Security and app documentation

[https://fake.com)

| SIP         | APR      |
|-------------|------------|
| SIP-REDACTED | APR-REDACTED |

---

## Roles

### Required for Development

| Name                  | Notes                                                                                                                                        |
|-----------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| app-devs              | It's just a distribution list. We get notifications from this group                              |
| gcp-app-prod          | Need this to get access to the gcp project |
| app-access          | Need this to get access to the frontend |
| app-SQLAdmin          | Need for access to the db                                                                                                                    |
| app-storage-MOD           | Needed to be able to modify artifacts in our request storage       |

### Break glass Roles

| Name             | Notes                                                                                                                          |
|------------------|--------------------------------------------------------------------------------------------------------------------------------|
| app-break-glass           | added to elevated account for mod rights to db        |


---

## Repos

| Name             | Link                   | Description                                                                                                                                  |
|------------------|------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| MY CRUD App      | [https://fake.com)     | It's the Blazor application used for frontend access                                                                                         |
| Internal API     | [https://fake.com)     | This is a dotnet REST api that the frontend uses to access db actions                                                                        |
| Library  | [https://fake.com)     | Used to share POCOs across the different repositories to avoid duplication.                                          |
| Workers   | [https://fake.com)     | The workers actually runs the stored procs that create the data used for requests, it sends email and pretty much handles all the 'stuff' |
| Work Distributer     | [https://fake.com)     | This is the orchestrating api. It calls the workers for various flows. It is called by the scheduler routinely                    |
| Customer API     | [https://fake.com)     | This is the customer api. Used for Daemon instead of user interaction with our services                                  |
| DB as code        | [https://fake.com)     | This is our code representation of our database. It's used for tracking changes to schema as well as stored procedures.                    |

---

## Service Accounts and More

| Account                  | Notes                                                                                                                                                                         |
|--------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| svc-app-1$           | Used to run apps that need to connect to the db.  |
| svc-app-prod   | BQ project access   |
| CLIENT-ID-REDACTED       | client id for Graph API|


---

## App Servers

| Server     | IP       | Description                                          |
|------------|----------|------------------------------------------------------|
| app-web01  | 10.0.1.1 | server to hold the frontend                  |
| app-web02  | 10.0.1.2 | server to hold the frontend PT 2             |
| app-api01  | 10.0.1.3 | server - Customer API                        |
| app-api02  | 10.0.1.4 | server - Customer API PT 2                   |
| app-iapi01 | 10.0.2.1 | server - Internal API                        |
| app-iapi02 | 10.0.2.2 | server - Internal API PT 2                   |
| app-svc01  | 10.0.2.3         | server - worker and work distributor              |
| app-svc02  |   10.0.2.4       | server - worker and work distributor PT 2         |

---

## DB Servers

| Server          | Cluster          | Description                                                                                   |
|-----------------|------------------|-----------------------------------------------------------------------------------------------|
| db-broker-prod  | db-api                 | api rbac  |
| db-app-prod01a  | db-app-prod01    | Primary frontend connection |
| db-etl-prod01a  | db-etl-prod01    | It holds some of the data we use as a result of ETLs                                          |                                        |
| db-etl-prod02a  | db-etl-prod02    | It holds the other data we use as a result of ETLs                                            |

---

## Storage Locations

[https://fake.com) — App_Prod

---

## CI Jobs

It might be helpful to have these because you just can't rely on any CI system to actually build

| Link                   | Notes                                                               |
|------------------------|---------------------------------------------------------------------|
| [https://fake.com)     | library — to be used across all repos |
| [https://fake.com)     | work-distributor                                                        |
| [https://fake.com)     | app frontend                                                        |
| [https://fake.com)     | workers                                                      |

---

## Secondary CI Jobs
Why build in one location, when we could build in two.

| Link               | Notes        |
|--------------------|--------------|
| [https://fake.com) | api  |
| [https://fake.com) | customer-api |

---

## Deploy

This app deploys via a deployment tool. Automatically does after build, but for version rollbacks

| App               | Link               | Notes |
|-------------------|--------------------|-------|
| customer api      | [https://fake.com) |       |
| App frontend      | [https://fake.com) |       |
| api | [https://fake.com) |       |
| work-distributer      | [https://fake.com) |       |
| workers   | [https://fake.com) |       |

---

## Scheduler Admin

The work distributor service executes the following on a schedule:

[https://fake.com)

---


## Load Balancers

 Name                  | IP        | Notes            |
-----------|-----------|------------------|
 app-api.example.com   | 10.0.10.1 | For Customer API |
| app-web.example.com   | 10.0.10.2 | For Frontend     |
| app-iapi.example.com  | 10.0.20.1 | For Internal API |

---
## Architecture

### Production
```mermaid
---
title: CRUD Production Architecture
config:    
    flowchart:
        defaultRenderer: "elk"
        Padding: 30
---
graph LR;    

    LB1[LB1]
    LB2[LB2]
    LB3[LB3]
    Scheduler["`
        Scheduler
    `"]
    STORAGE["`
      STORAGE
    `"]
    DBBROKER["`
        DBBROKER
    `"]
    web01["`
        01
    `"]
    web02["`
        02
    `"]

    api01["`
        01
    `"]
    api02["`
        02
    `"]    

    iapi01["`
        01
    `"]
    iapi02["`
        02
    `"]    

    app01["`
        01
    `"]
    app02["`
        02
    `"]

    USERS
        subgraph EXT_DB_2["Not our DBs"]
            direction LR
            EXT_A[A]
            EXT_B[B]
            EXT_C[C]
        end
        USERS[USERS]
            DAEMONS[Daemons]
            LB1
                LB2  
                subgraph WEB_SERVERS[" Web"]
                    direction TB
                    web01
                    web02
                end
                subgraph API_SERVERS[" CAPI"]
                    direction TB
                    api01
                    api02
                end
            Scheduler
            DBBROKER
            LB3
            subgraph IAPI_SERVERS[" API"]
                direction TB
                iapi01
                iapi02
            end
            subgraph APP_SERVERS["Worker"]
                direction TB
                app01
                app02
            end
            subgraph DB["Our DBs"]
                direction LR
                subgraph DB_1["DB_1"]
                    direction TB
                    001
                end

                subgraph DB_4["DB_4"]
                    direction TB                  
                    003
                    004
                end
                subgraph DB_2["DB_2"]
                    002
                end
            end
            STORAGE


    USERS --- LB1
    DAEMONS --- LB2
    LB1 --- WEB_SERVERS    
    LB2 --- API_SERVERS
    WEB_SERVERS & API_SERVERS --- LB3
    LB3 --- IAPI_SERVERS       

    IAPI_SERVERS & APP_SERVERS --- DB_1
    IAPI_SERVERS --- DBBROKER
    IAPI_SERVERS & APP_SERVERS --- STORAGE
    


    Scheduler --> APP_SERVERS
    
    DB_2 --- EXT_DB_2
    DB_2 --- DB_4
    DB_1 --- EXT_DB_2 & DB_4

    classDef sspStyle fill:#E67E2260,stroke:#E67E22,stroke-width:2px,color:#FFF
    class Scheduler,STORAGE,DBBROKER sspStyle
```
