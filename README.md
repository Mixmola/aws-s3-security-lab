# AWS S3 Security Lab

## Project Overview

This is a hands-on AWS cloud security project focused on securing Amazon Simple Storage Service (Amazon S3) and implementing the principle of least privilege using AWS Identity and Access Management (IAM).

The project was created as part of my journey into cloud security, where I am developing practical skills by working with AWS services, configuring security controls, and testing access permissions.

## Project Objectives

- Secure an S3 bucket against public access.
- Configure server-side encryption.
- Enable S3 bucket versioning.
- Create and apply a custom IAM policy.
- Implement least-privilege access control.
- Test allowed and denied permissions using the IAM Policy Simulator.

## AWS Services Used

- Amazon S3
- AWS Identity and Access Management (IAM)
- IAM Policy Simulator

## Project Status

<badge color="success">Hands-on lab completed</badge>

Initial S3 security configurations and IAM permission simulations have been completed. Further validation and documentation are ongoing.

## Learning Approach

I believe in learning by doing. This repository documents my practical exercises, configurations, challenges, findings, and lessons learned as I build my foundation in cloud security.

## Repository Structure

Documentation, policy files, screenshots, and security findings will be organised in this repository as the project develops.
## Project Evidence

The screenshots folder contains visual evidence of the AWS configurations and IAM permission tests completed during this project.

| Screenshot | Description |
|---|---|
| [![01](screenshots/01-block-public-access.png.png)](screenshots/01-block-public-access.png.png) | S3 Block Public Access configuration |
| [![02](screenshots/02-default-encryption.png.png)](screenshots/02-default-encryption.png.png) | Default server-side encryption using SSE-S3 |
| [![03](screenshots/03-bucket-versioning.png.png)](screenshots/03-bucket-versioning.png.png) | S3 bucket versioning enabled |
| [![04](screenshots/04-iam-least-privilege-policy.png.png)](screenshots/04-iam-least-privilege-policy.png.png) | Custom IAM policy JSON |
| [![05](screenshots/05-test-user-permissions.png.png)](screenshots/05-test-user-permissions.png.png) | IAM test user and attached policy |
| [![06](screenshots/06-iam-policy-simulator-results.png.png)](screenshots/06-iam-policy-simulator-results.png.png) | Results of five IAM permission simulations |
