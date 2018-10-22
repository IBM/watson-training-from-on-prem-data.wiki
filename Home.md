# Short Name

Train a cloud-based machine learning model using on-premise data

# Short Description

Leverage a Secure Gateway to allow Watson Studio to access your on-premise data for training.

# Offering Type

Artificial Intelligence

# Introduction

Many companies and individuals struggle to use their on-premises data — the kind of data that lives on a local machine, within your data center, behind your firewall — for machine learning in the cloud. It can be challenging to find a quick, easy, and secure solution for connecting resources in a protected environment to resources in the cloud.

With Watson Studio & Machine Learning, Db2, and Secure Gateway, it is possible to establish a secure, persistent connection between your on-premises data and the cloud to train machine learning models leveraging cloud computing resources like Spark, elastic environments, and GPUs.

# Author

By Shruthi Subbaiah Machimada, Dolph Mathews

# Code

* https://github.com/IBM/watson-training-from-on-prem-data

# Video

None

# Overview

In this guide, we will create an on-premises Db2 database on our local computer, populate it, and then connect it to Watson Studio via Secure Gateway. Then, we'll read Buildings Violations data from this database and build a model to predict the likelihood that a particular building will FAIL an inspection based on historical data from the City of Chicago. After we build the model, we will deploy it as an API endpoint with Watson Machine Learning that only authorized users can access.

When the reader has completed this Code Pattern, they will understand how to:

* Configure a secure gateway to IBM Cloud
* Connect Watson Studio to an on-premise Db2 database
* Create a machine learning model

![Architecture](https://raw.githubusercontent.com/IBM/watson-training-from-on-prem-data/master/doc/source/images/architecture.png)

## Flow

1. Source data is retained in on-premise Db2 database.
2. Data is accessible to Watson Studio via a Secure Gateway.
3. Secure gateway is utilized to train a cloud-based machine learning model.


## Included components

* [Watson Studio](https://www.ibm.com/cloud/watson-studio): Build and train
  AI models, and prepare and analyze data, in a single, integrated environment.
* [Secure Gateway](https://www.ibm.com/cloud/secure-gateway): Create a secure,
  persistent connection between your protected environment and the cloud.
* [Db2](https://www.ibm.com/analytics/us/en/db2/): On-premises database optimized
  to deliver industry-leading performance while lowering costs.

## Featured technologies

* [Docker](https://www.docker.com/): Docker containers wrap up software and its
  dependencies into a standardized unit for software development that includes
  everything it needs to run: code, runtime, system tools and libraries.

# Blog

Drafting blog post here: https://ibm.box.com/s/rxoxxewt498w3dx8a9bh2mtd4iwg447w

# Links

* [Watson Studio](https://dataplatform.cloud.ibm.com/docs/content/getting-started/welcome-main.html)
* [Secure Gateway](https://console.bluemix.net/docs/services/SecureGateway/index.html)
* [Db2](https://www.ibm.com/support/knowledgecenter/SSEPGG_10.5.0/com.ibm.db2.luw.kc.doc/welcome.html)