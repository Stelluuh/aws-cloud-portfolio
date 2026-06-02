# AWS Cloud Portfolio

Welcome to my AWS Cloud Portfolio.

This repository documents my hands-on AWS learning journey as I work toward becoming a Cloud Engineer and Solutions Architect.

The projects in this repository are based on practical labs and exercises designed to build experience with AWS services, cloud security, identity and access management, networking, and cloud architecture.

As I progress through my training, I will continue adding projects, screenshots, notes, and lessons learned.

---

## Current Projects

### 1. IAM Policy Simulator: Validating Least Privilege

**AWS Services Used**

* IAM
* IAM Policy Simulator
* Amazon S3

**Concepts Covered**

* IAM Users
* IAM Policies
* Implicit Deny
* Explicit Allow
* Principle of Least Privilege

**Project Summary**

Created an IAM user with no permissions and used the IAM Policy Simulator to validate access. Tested a custom policy that allowed only the `s3:ListAllMyBuckets` action and confirmed that all other S3 actions remained denied.

---

### 2. Delegating S3 Permissions to EC2 Using IAM Roles

**AWS Services Used**

* IAM
* EC2
* S3
* AWS STS
* CloudShell

**Concepts Covered**

* IAM Roles
* Trust Policies
* Instance Profiles
* Temporary Credentials
* AWS CLI

**Project Summary**

Configured an EC2 instance to securely access Amazon S3 using an IAM Role rather than AWS access keys. Verified that the instance initially had no AWS permissions, then attached an Instance Profile and confirmed successful access to S3 using temporary credentials provided through AWS STS.

---

## Skills Being Developed

### Security & Identity

* IAM Users
* IAM Policies
* IAM Roles
* Trust Policies
* Least Privilege
* AWS STS

### Compute

* Amazon EC2
* EC2 Instance Connect

### Storage

* Amazon S3

### Tools

* AWS CLI
* AWS CloudShell
* GitHub
* AWS Management Console

---

## Current Certifications & Training

### Completed

* AWS Certified Cloud Practitioner (CLF-C02)
* Flatiron School Software Engineering Program

### In Progress

* AWS Solutions Architect Associate (SAA-C03)
* Digital Cloud Training Cloud Mastery Program

---

## Repository Goal

This repository serves as a collection of hands-on AWS projects, notes, screenshots, and lessons learned as I continue building practical cloud experience.
