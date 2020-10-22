# CI/CD Pipeline

## Infrastructure CI/CD pipeline

You can find pipeline script in [hivereview/article-hosting-infrastructure](https://github.com/hivereview/article-hosting-infrastructure) repository under [.github/workflows/curie.yaml](https://github.com/hivereview/article-hosting-infrastructure/blob/master/.github/workflows/curie.yaml)

Infrastructure pipeline consists of next steps:
1. Latest code checkout
2. Terraform v.0.12.29 install
3. Environment variables setup
4. New terraform modules init and change plan creation.
5. Change plan apply.

Please note that terraform plan uses file output, so different errors and warnings could be handled prior to applying.

![Infrastructure CI/CD pipeline](./ELF_CI_CD_infra_pipeline.png)



## Applications CI/CD pipeline



### Article Hosting CI/CD pipeline

You can find pipeline script in [hivereview/article-hosting](https://github.com/hivereview/article-hosting) repository under [.github/workflows/ci.yaml](https://github.com/hivereview/article-hosting/blob/main/.github/workflows/ci.yaml)
1. Latest code checkout
2. Build docker image
3. Run linter against code
4. Run unit tests 
5. Run end-to-end test suite
6. Publish e2e test report as a job artifact
7. Push Docker image to registry
8. Deploy new version to K8S cluster with Helm
9. Notify Slack. Please note this step will be executed only on failure.

### Article Hosting importer CI/CD pipeline

You can find pipeline script in [hivereview/article-hosting-importer](https://github.com/hivereview/article-hosting-importer) repository under [.github/workflows/main.yaml](https://github.com/hivereview/article-hosting-importer/blob/master/.github/workflows/main.yaml) 
1. Latest code checkout
2. Build docker image
3. Run linter against code
4. Push Docker image to registry
5. Deploy new version to K8S cluster with Helm
6. Notify Slack. Please note this step will be executed only on failure.

![Applications CI/CD pipeline](./ELF_CI_CD_pipeline.png)
