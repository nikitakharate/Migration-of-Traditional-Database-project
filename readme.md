# Migration of a Traditional Database Environment to Amazon RDS (Transition from IaaS to PaaS)

## Introduction

This project focuses on demonstrating how a traditional relational database deployed on an *AWS EC2 instance under the IaaS model* can be migrated to **Amazon RDS, which operates as a PaaS offering**. The intention of this project is to provide practical insight into how organizations can move away from self-managed database infrastructure and adopt AWS-managed database services to improve scalability, availability, and operational efficiency.

In this implementation, a database named *amazon* is initially hosted and managed manually on an EC2 instance. The same database is later migrated to *Amazon RDS, clearly representing a shift from **Infrastructure as a Service (IaaS)* to *Platform as a Service (PaaS)*, where database administration tasks are largely handled by AWS.


![alt text](mig1.png)
---

## Project Overview

- A traditional relational database deployed on an *Amazon EC2 instance*
- Database used in the project: *amazon*
- Destination managed database service: *Amazon RDS*
- Migration approach follows *IaaS → PaaS* model
- Complete data transfer achieved from the EC2-hosted database to Amazon RDS

---

## Technologies and AWS Services Used

- *Amazon EC2* – Used to host and manage the traditional database environment under IaaS
- *Amazon RDS* – Acts as the managed relational database platform under PaaS
- *MySQL / MariaDB* – Relational database engine used for data storage
- *Amazon Linux* – Operating system installed on the EC2 instance
- *AWS Security Groups* – Responsible for controlling network-level access
- *mysqldump* – Command-line utility used for exporting database data
- *SSH* – Provides secure remote access to the EC2 instance

---

## Project Architecture

1. The relational database *amazon* is installed and runs on an EC2 instance.
2. A new Amazon RDS instance is provisioned using the same database engine.
3. Database data is extracted from the EC2 instance using dump utilities.
4. The exported SQL file is imported into the Amazon RDS instance.
5. Applications can be reconfigured to connect to the RDS endpoint instead of the EC2 database.

---
## Step-by-Step Project Implementation

### Step 1: Setting Up EC2 for the Traditional Database

- An EC2 instance is launched using the Amazon Linux operating system.
- The MySQL/MariaDB database server is installed and started.
- A new database named *amazon* is created on the EC2 instance.

bash
sudo yum update -y
sudo yum install mariadb-server -y
sudo systemctl start mariadb
sudo systemctl enable mariadb

![alt text](mig2.png)
Create database:

sql
CREATE DATABASE amazon;

![alt text](mig3.png)
---

### Step 2: Adding Sample Records to the Database

To simulate a real-world database, a sample table is created and populated with data inside the *amazon* database.

sql
USE amazon;
create table user (id int, name varchar(100),city varchar(100),age int);

insert into user values (1,"rohan","pune",23);
insert into user values(2,"sakshi","mumbai",24);
insert into user values(3,"rahul","pune",24);

![alt text](mig4.png)
---

### Step 3: Provisioning the Amazon RDS Instance

- Open the *Amazon RDS Dashboard* from the AWS Management Console.
- Create a new RDS instance using MySQL/MariaDB as the database engine.
- Configure required settings including:
  - Database instance identifier
  - Master username and password
  - VPC and security group
- Ensure inbound access is allowed from the EC2 security group so that migration can take place.

---
![alt text](mig5.png)
### Step 4: Exporting the Database from EC2 (IaaS)

Once the EC2 database is ready, the database contents are exported using the *mysqldump* utility.

bash
sudo mysqldump -u root -p amazon > amazon_bkp.sql


---

### Step 5: Importing Data into Amazon RDS (PaaS)

The exported SQL dump file is then imported into the Amazon RDS database using the RDS endpoint.

bash
mysql -h <RDS-ENDPOINT> -u <username> -p amazon < amazon.sql>
sudo mysql -h rds-db.c16w68u6ormo.us-west-1.rds.amazonaws.com -u admin -p

![alt text](mig6.png)
---
### Step 6: Validating the Migration

- Connect to the Amazon RDS database instance.
- Verify that all tables and records have been migrated successfully.

sql
USE amazon;
SELECT * FROM user;


---

## Key Differences Between IaaS and PaaS

| Feature           | Traditional Database on EC2 | Amazon RDS                 |
| ----------------- | --------------------------- | -------------------------- |
| Server Management | User Managed                | AWS Managed                |
| Backup Process    | Manual                      | Automatic                  |
| Scaling Method    | Manual                      | Automated                  |
| Patch Management  | Manual                      | Handled by AWS             |
| Availability      | Managed by User             | Built-in High Availability |

---
## Benefits of Migrating to Amazon RDS

- Significantly reduces database administration effort
- Provides automatic backups and maintenance
- Offers improved fault tolerance and availability
- Enables easier and faster scaling
- Enhances security through managed configurations

---

## Conclusion

This project successfully illustrates the migration of a traditional relational database named *amazon* from an *EC2-based IaaS environment* to *Amazon RDS under the PaaS model*. The migration highlights how organizations can modernize their database infrastructure by leveraging AWS-managed services, resulting in improved scalability, reliability, and operational simplicity.

Such migrations are commonly adopted in enterprise cloud environments and form a foundational step in cloud transformation strategies.

---

*Successful migration from IaaS to PaaS using AWS EC2 and Amazon RDS* 
