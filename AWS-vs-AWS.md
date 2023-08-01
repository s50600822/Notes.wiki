
## Secrets
https://acloudguru.com/blog/engineering/an-inside-look-at-aws-secrets-manager-vs-parameter-store


Feature | Secret Manager | Parameter Store
-- | -- | --
Storage | Centralized storage for secrets | Key-value storage for configuration
Secret Types | Supports various secret types | Only supports string values
Encryption | Secrets encrypted at rest and in transit | Secrets encrypted at rest and in transit
Access Control | Fine-grained IAM-based access control | Supports IAM-based access control
Integration | Seamless integration with other Google Cloud services | Native integration with AWS services
Versioning | Supports versioning of secrets | Does not support versioning
Auditing | Logs and tracks secret access | Logs and tracks parameter access
Secret Rotation | Supports automated secret rotation | Manual secret rotation
Cross-Region Replication | Supports replication of secrets across regions | Does not support cross-region replication
Cross Account | ✅︎ | ❌
Cost | cheap | FREE for Standard

## Computer/Container
<img width="595" alt="Screenshot 2023-06-29 at 3 52 58 pm" src="https://github.com/s50600822/Notes/assets/5586453/896a1ca2-f66d-4aa3-8d50-f96dfb04d99b">


## DB

### RDS Cluster vs Aurora
<img width="803" alt="Screenshot 2023-06-22 at 3 22 53 am" src="https://github.com/s50600822/Notes/assets/5586453/7dd62687-eddd-4871-898f-f8f5c489de01">


## Migration

### Overview

<img width="1134" alt="Screenshot 2023-05-30 at 5 01 40 pm" src="https://github.com/s50600822/Notes/assets/5586453/30474ae6-36f1-4877-a0ad-90362ee69848">

### snow vs datasync
<img width="1136" alt="Screenshot 2023-05-30 at 4 58 33 pm" src="https://github.com/s50600822/Notes/assets/5586453/8e936020-f093-4001-baeb-af762719c44e">


### datasync vs dms
https://www.reddit.com/r/AWSCertifications/comments/uz4ow8/data_sync_vs_data_migration_service/

## MQ

<img width="935" alt="Screenshot 2023-06-30 at 6 52 22 am" src="https://github.com/s50600822/Notes/assets/5586453/71a638d5-641c-4f99-9cd8-9136353a49e4">

## LB
[ALB vs NLB vs CLB ](https://aws.amazon.com/elasticloadbalancing/features/)


###= Cloudfront

https://aws.amazon.com/blogs/aws/introducing-cloudfront-functions-run-your-code-at-the-edge-with-low-latency-at-any-scale/

<img width="629" alt="Screenshot 2023-07-07 at 3 02 45 pm" src="https://github.com/s50600822/Notes/assets/5586453/5e58d09d-2578-4197-878d-787952ae42e7">

### S3 
[Gateway vs VPC Endpoint](https://aws.amazon.com/blogs/architecture/choosing-your-vpc-endpoint-strategy-for-amazon-s3/)