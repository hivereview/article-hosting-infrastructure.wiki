# Requirements and tools

## Overview

Article Hosting infrastructure is based on next factors :
* Cloud-native architecture 
* Infrastructure-as-Code approach
* Infrastructure CI/CD pipelines
* Possibility to scale up/down application easily

## Requirements

As was mentioned in Overview section, application has been developed using cloud-native architecture with AWS as cloud service provider.

Next AWS services are required to run application in production:
* AWS EKS - K8S cluster to run application on
* AWS DocumentDB - application database
* AWS S3 - file storage
* AWS SQS - notifications queue
* AWS SES - email notifications
* AWS Route53 and ACM - DNS and SSL management
* AWS CloudWatch - logging and monitoring

Next images were used in development environment as replacement of AWS services  
* [minio](https://hub.docker.com/r/minio/minio) - AWS S3 
* [alpine-sqs](https://hub.docker.com/r/roribio16/alpine-sqs/) - AWS SQS
* [aws-ses-local](https://hub.docker.com/r/jdelibas/aws-ses-local) - AWS SES
* [alpine-mongo:3.6.5-0](https://hub.docker.com/r/mvertes/alpine-mongo) - AWS DocumentDB

Please refer to [this page](https://github.com/hivereview/article-hosting/wiki/Running-service-locally) in order to run Article Hosting application locally.


## Tools

| Name | Comment | 
| ---- | ------- | 
| GitHub | Version Control System | 
| GitHub Actions | CI/CD platform | 
| Docker Hub | Docker registry | 
| Terraform | Infrastructure-as-Code | 
| AWS | Cloud provider | 
| Kubernetes | Container-orchestration platform | 
| Helm | Kubernetes deployment |

## Links to used Terraform modules

* [VPC module](https://registry.terraform.io/modules/terraform-aws-modules/vpc/aws/latest)
* [AWS EKS module](https://registry.terraform.io/modules/terraform-aws-modules/eks/aws/latest)

## Links to used AWS services documentations

* [EKS](https://docs.aws.amazon.com/eks/?id=docs_gateway)
* [S3](https://docs.aws.amazon.com/s3/?id=docs_gateway)
* [Document DB](https://docs.aws.amazon.com/documentdb/?id=docs_gateway)
* [ACM](https://docs.aws.amazon.com/acm/?id=docs_gateway)
* [Route 53](https://docs.aws.amazon.com/route53/?id=docs_gateway)
* [VPC](https://docs.aws.amazon.com/vpc/?id=docs_gateway)
* [SQS](https://docs.aws.amazon.com/sqs/?id=docs_gateway)
* [SES](https://docs.aws.amazon.com/ses/?id=docs_gateway)
* [CloudWatch](https://docs.aws.amazon.com/cloudwatch/?id=docs_gateway)