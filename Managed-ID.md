Change Title:
Creation of Temporary Managed Identities for SQL Deployments in Dev Environments

Change Description:
Purpose of the Change:
To support the AIB Data Platform team’s use of Liquibase for deploying database-level objects to SQL Managed Instances within development environments.

Detailed Description:
This change introduces three temporary User Assigned Managed Identities in the Dev environment to enable secure and automated deployments of SQL objects (tables, views, procedures, etc.) across the PAY, EDB, and CRD Value Streams.

The identities will be deployed as follows:

PAY Value Stream

Name: manid-sqllb-pay-lz-dev-neu-001

Resource Group: rg-sql-pay-lz-dev-neu-001

Subscription: sub-pay-dev-neu-001

EDB Value Stream

Name: manid-sqllb-edb-lz-dev-neu-001

Resource Group: rg-sql-edb-lz-dev-neu-001

Subscription: sub-edb-dev-neu-001

CRD Value Stream

Name: manid-sqllb-crd-lz-dev-neu-001

Resource Group: rg-sql-crd-lz-dev-neu-001

Subscription: rg-sql-crd-lz-dev-neu-001

Reference:
[HLD - Azure SQL Databases for Mobile4 Value Streams – Cloud Foundations – AIB IT Wiki](https://example.com/)