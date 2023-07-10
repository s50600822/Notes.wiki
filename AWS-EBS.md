gp2 3 IOPS per GiB - https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/general-purpose.html

gp3 500 IOPS per GiB - https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/general-purpose.html

io2 50:1 - https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/provisioned-iops.html#EBSVolumeTypes_piops

io3 500:1 - https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/provisioned-iops.html#EBSVolumeTypes_piops


gp2 Volumes 5,334 GiB and larger are provisioned with 16,000 IOPS.

gp3 Maximum IOPS can be provisioned for volumes 32 GiB or larger (500 IOPS per GiB × 32 GiB = 16,000 IOPS). A gp3 volume can range in size from 1 GiB to 16 TiB.

io1 volume 1,280 GiB in size or greater (50 × 1,280 GiB = 64,000 IOPS)

io2 volume 128 GiB in size or greater (500 × 128 GiB = 64,000 IOPS)

[AWS re:Invent 2015 | (STG403) Amazon EBS: Designing for Performance](https://www.youtube.com/watch?v=2wKgha8CZ_w)

[IO2 tier pricing](https://aws.amazon.com/about-aws/whats-new/2020/12/aws-announces-tiered-pricing-for-input-output-operations-per-second-iops-charges-for-amazon-elastic-block-store-ebs-io2-volume-reducing-the-cost-of-provisioning-peak-iops-by-15-percent/)

[AWS AMER Summit Aug 2021: Managing Amazon EBS snapshots & AMIs with Amazon Data Lifecycle Manager](https://www.youtube.com/watch?v=ZLAVkv_oFcE)

[ Automating Amazon EBS volume resizing with AWS Step Functions and AWS Systems Manager](https://aws.amazon.com/blogs/storage/automating-amazon-ebs-volume-resizing-with-aws-step-functions-and-aws-systems-manager/)

https://github.com/awslabs/amazon-ebs-autoscale

https://github.com/aws-samples/aws-ebs-snapshots-awsorganizations/blob/main/GetSnapshotDetailsAllAccountsOU.py
