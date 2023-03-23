# Introduction

Welcome to the Compliant IaC using AWS CDK for RDS Aurora MySQL, Next.js Amplify CI/CD Stacks, and Optional Pinpoint Project Wiki page. This page is designed to provide an overview of the project, its goals and objectives, its target audience, and assumptions and prerequisites.


## Project Description
This project is an Infrastructure-as-Code (IaC) solution for deploying a scalable and compliant web application on Amazon Web Services (AWS). It uses the AWS Cloud Development Kit (CDK) to provision AWS resources, including RDS Aurora MySQL, Next.js web application, and AWS Amplify for CI/CD pipelines. The project is designed to pass SOC 2, GDPR, and HIPAA controls by leveraging AWS Configs and CloudWatch monitoring and alerts. An optional Pinpoint project can be added to provide user engagement features.

## Goals and Objectives
The primary goal of this project is to provide developers with a compliant and scalable infrastructure for deploying web applications on AWS. To achieve this goal, the project provides the following:

AWS resources are provisioned with the CDK compliant with SOC 2, GDPR, and HIPAA regulations.
Best practices for creating VPCs properly, managing credentials with Secret Manager, rotating keys, and configuring database security groups while allowing access from anywhere.
* Runbooks for common incidents should be developed to improve incident response and minimize downtime.
* CloudWatch monitoring and alerts proactively monitor and detect issues.
* Proper IAM permissions and access control are needed.

## Target Audience
This project is intended for developers, DevOps engineers, and IT professionals looking to deploy a compliant and scalable web application on AWS. The target audience should have basic knowledge of AWS services, the AWS CDK, and web development concepts.

## Assumptions and Prerequisites
This project assumes that you have the following:

* An AWS account with sufficient permissions to create and manage AWS resources is required.
* A basic understanding of AWS services, the AWS CDK, and web development concepts is required.
* Basic SOC 2, GDPR, and HIPAA compliance knowledge are required.

## Table Of Contents
### [Getting Started](https://github.com/andrewwint/cdk-compliant-aurora-nextjs/wiki/Getting-Started)

