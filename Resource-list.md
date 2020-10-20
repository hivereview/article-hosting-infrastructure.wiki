# Resource List

This page contains lists of main resources that are required for normal application work.
Please note these lists doesn`t include such resources as IAM roles, users or policies, security groups, CloudWatch log groups etc.

## AWS Resources 

| Name | Resource type |Comment |
| ------ | ------ | ------ |
| curie | VPC | Created with Terraform module to reduce code |
| article.hosting | Route 53 Hosting Zone | Created manual | 
| N/A | ACM Certificate | Amazon issued certificate for domain |
| hive-article-storage--curie | S3 bucket | General storage for additional files |
| hive-article-hosting-import--curie | S3 bucket | Import bucket for new articles |
| hive-article-hosting-archive--curie | S3 bucket | Archive bucket for imported articles |
| hive-docdb-curie | Document DB | Mongo 3.6 compatible database as article storage |
| hive-article-hosting-sqs--curie | SQS | Queue for import notifications |
| N/A | SES | SES domain for email notifications |
| hive-eks--curie | EKS | Kubernetes cluster (K8S version 1.16) |

![AWS diagram](./ELF_AWS_Diagram.png)

## K8S Resources

| Name | Resource type |Comment |
| ------ | ------ | ------ |
| article-hosting--frontend | Deployment | Main application |
| article-hosting-importer | Cronjob | Article import application |
| image-server | Deployment | Cantaloupe Image server |
| external-dns | Deployment | Synchronizes ingress with Route 53 |
| ingress-nginx | Ingress Controller | Nginx ingress controller |
| cloudwatch-agent | Daemon set | CloudWatch Agent deployment |
| fluentd-cloudwatch | Daemon set | FluentD deployment |

![K8S diagram](./ELF_K8S_diagram.png)