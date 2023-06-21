[How do I associate a Route 53 private hosted zone with a VPC on a different AWS account?](https://www.youtube.com/watch?v=2GvcB_1dI1o)

[How can I redirect one domain to another in Route 53?](https://www.youtube.com/watch?v=N0oHSizpKBk)

[Route 53 Resolver for Hybrid Clouds](https://aws.amazon.com/blogs/aws/new-amazon-route-53-resolver-for-hybrid-clouds/)
![r53resolver](https://github.com/s50600822/Notes/assets/5586453/8ba524d1-6b35-4202-a9c7-6140345c5de1)
![R53Resolver_TransitGW](https://github.com/s50600822/Notes/assets/5586453/93a8dedb-e96c-4399-84e0-b4d032fb4eaf)

[Route 53 Resolver inbound endpoint to resolve DNS records in a private hosted zone](https://www.youtube.com/watch?v=GTwajBL0uzU)

[create-vpc-association-authorization](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/route53/create-vpc-association-authorization.html)


https://aws.amazon.com/blogs/architecture/using-route-53-private-hosted-zones-for-cross-account-multi-region-architectures/
https://aws.amazon.com/blogs/networking-and-content-delivery/centralized-dns-management-of-hybrid-cloud-with-amazon-route-53-and-aws-transit-gateway/


Feature | CNAME Record | ALIAS Record
-- | -- | --
Supported Zone | Can be used in any DNS zone in Route 53. | Can only be used within Route 53 hosted zones.
Target | Can point to any DNS record or domain. | Can point to specific AWS resources (e.g., Elastic Load Balancers).
Root Apex | Cannot be used for the root domain (e.g., example.com). | Can be used for the root domain (e.g., example.com).
TTL Control | TTL is controlled by the authoritative DNS for the target. | TTL is controlled by Route 53 and set to a low value (e.g., 60 seconds).
AWS Integration | Cannot be used with some AWS services like AWS CloudFront. | Specifically designed for seamless integration with AWS services.
DNS Resolution | Results in an additional DNS lookup for each resolution. | Resolves to the target IP address without additional lookups.
Health Checks | Cannot be used for health checks or failover configurations. | Can be used for health checks and failover configurations.
Can point to rootdomain | NO | YES
Res $ | YES | FREE

