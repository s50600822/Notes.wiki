# Networking - Securing Hybrid Access
Labuser does not have permission to create the necessary S3 Endpoint. 

Issue: **The tagging ** - Remove the tag that added by default and all is good.

<img width="1432" alt="Screenshot 2023-07-17 at 10 57 28 pm" src="https://github.com/s50600822/Notes/assets/5586453/ee5e7f98-2521-49dd-a0e3-94b6496db0ee">


<img width="1337" alt="Screenshot 2023-07-17 at 10 38 12 pm" src="https://github.com/s50600822/Notes/assets/5586453/5662640e-8732-4d73-aae8-3ebc799040ad">

Error on AWS Console:
```
You are not authorized to perform this operation. Encoded authorization failure message: FDOXu_c_YtORioaR476fIxxenaZBBKsA-sr2i5TwuYUoK-k_bEryU4XyNZxO3yeufJktzRohM4NhTUPTel3VJ0DdJ_8w4-TBKpl2O3AL0kDlgRzjquYaKwgtlHtdepqvTrt3fFf1HA2tihQ-djQzT2ODcl3kvpWBexpkuoK5UwMAp5KR3pqLpjS_ps0h8Xw4seDnORkaTOvWDd7i6yROEILdQ2CN2XgrEcugoL1ewdMa6yOUH6OgouCgQ0F9oeDYemSDB9ujBHHmwfas7bN7MP7afbCGbBcjaA6L_NX5kEN2-of942-qNgdvOekNZXIWaXZMq3qtaICfAJddHMw6IHpWsZe8MoPeHJhVob32wZ8Omobdbg0ub_zasqpZQHIwHVUyefzrbMTGiw60m8kyxr2bUpTvOV7sGAToK9koWPqu9fHGCqaxagPeFG7IiKnyHsEOyzCKBK4iJMOJwpk_O0FevvoOqiVTM4hEN3puA6Sg4zP8L58EOpz0WyDFnrOm9GzhzLvf7x9OqlXwytwTflmXWm1zGYdm9uv7KCpIB1mpB1EdTjElflMd_b079Rs1xxlS7NEynEZYs55eFf3czY9QUZwtft0xFSmbcM2MTZbzfiCMo7hppnfnnML7G1yfMlCxeA
```

Req header
```
{"headers":{"X-Amz-User-Agent":"aws-sdk-js/2.963.0 promise","Content-Type":"application/x-www-form-urlencoded; charset=utf-8"},"path":"/","method":"POST","region":"us-east-1","params":{},"contentString":"Action=CreateVpcEndpoint&DnsOptions.DnsRecordIpType=ipv4&IpAddressType=ipv4&PolicyDocument=%7B%0A%09%22Id%22%3A%20%22Policy1689597299836%22%2C%0A%09%22Version%22%3A%20%222012-10-17%22%2C%0A%09%22Statement%22%3A%20%5B%0A%09%09%7B%0A%09%09%09%22Sid%22%3A%20%22Stmt1689597297970%22%2C%0A%09%09%09%22Action%22%3A%20%22s3%3A%2A%22%2C%0A%09%09%09%22Effect%22%3A%20%22Allow%22%2C%0A%09%09%09%22Resource%22%3A%20%5B%0A%20%20%20%20%20%20%09%09%09%09%22arn%3Aaws%3As3%3A%3A%3Asha-406830288051-414%22%2C%0A%20%20%20%20%20%20%20%09%09%09%09%22arn%3Aaws%3As3%3A%3A%3Asha-406830288051-414%2F%2A%22%0A%20%20%20%20%20%20%20%5D%2C%0A%09%09%09%22Principal%22%3A%20%22%2A%22%0A%09%09%7D%0A%09%5D%0A%7D&PrivateDnsEnabled=false&SecurityGroupId.1=sg-081e60c63bad28563&ServiceName=com.amazonaws.us-east-1.s3&SubnetId.1=subnet-072a220184473ef44&SubnetId.2=subnet-0da2114bc9a7bb9d5&TagSpecification.1.ResourceType=vpc-endpoint&TagSpecification.1.Tag.1.Key=Name&TagSpecification.1.Tag.1.Value=s3&Version=2016-11-15&VpcEndpointType=Interface&VpcId=vpc-0a3d77dd595fa0812","operation":"createVpcEndpoint"}
```

Response
```
<?xml version="1.0" encoding="UTF-8"?>
<Response><Errors><Error><Code>UnauthorizedOperation</Code><Message>You are not authorized to perform this operation. Encoded authorization failure message: FDOXu_c_YtORioaR476fIxxenaZBBKsA-sr2i5TwuYUoK-k_bEryU4XyNZxO3yeufJktzRohM4NhTUPTel3VJ0DdJ_8w4-TBKpl2O3AL0kDlgRzjquYaKwgtlHtdepqvTrt3fFf1HA2tihQ-djQzT2ODcl3kvpWBexpkuoK5UwMAp5KR3pqLpjS_ps0h8Xw4seDnORkaTOvWDd7i6yROEILdQ2CN2XgrEcugoL1ewdMa6yOUH6OgouCgQ0F9oeDYemSDB9ujBHHmwfas7bN7MP7afbCGbBcjaA6L_NX5kEN2-of942-qNgdvOekNZXIWaXZMq3qtaICfAJddHMw6IHpWsZe8MoPeHJhVob32wZ8Omobdbg0ub_zasqpZQHIwHVUyefzrbMTGiw60m8kyxr2bUpTvOV7sGAToK9koWPqu9fHGCqaxagPeFG7IiKnyHsEOyzCKBK4iJMOJwpk_O0FevvoOqiVTM4hEN3puA6Sg4zP8L58EOpz0WyDFnrOm9GzhzLvf7x9OqlXwytwTflmXWm1zGYdm9uv7KCpIB1mpB1EdTjElflMd_b079Rs1xxlS7NEynEZYs55eFf3czY9QUZwtft0xFSmbcM2MTZbzfiCMo7hppnfnnML7G1yfMlCxeA</Message></Error></Errors><RequestID>3371dfb1-512f-449d-800d-e14a489e8302</RequestID></Response>
```


# Networking - Intelligent Application Protection
Labuser does not have permission to use Cloud9. There seems to be some necessary file inside cloud9 env that user needs to use to initiate shady requests to verify WAF Web ACL.

<img width="1382" alt="Screenshot 2023-07-18 at 12 07 25 am" src="https://github.com/s50600822/Notes/assets/5586453/e82de667-9036-4d01-907c-f0e201f1c076">

<img width="1410" alt="Screenshot 2023-07-18 at 12 06 22 am" src="https://github.com/s50600822/Notes/assets/5586453/d784c9ba-03c8-43bd-886d-0f53fbe7a8ed">

```
Error loading your environments. You don’t have the permission required to perform this operation. Ask your administrator to give you permissions.
Server message: "User: arn:aws:sts::307767252032:assumed-role/AWSLabsUser-9Kne31nkMiYUHR5JMG9CEr/project_universe_player is not authorized to perform: cloud9:DescribeEnvironmentMemberships on resource: * because no session policy allows the cloud9:DescribeEnvironmentMemberships action"
```
Response
```
Access-Control-Allow-Origin:
*
Access-Control-Expose-Headers:
x-amzn-RequestId,x-amzn-ErrorType,x-amzn-ErrorMessage,Date
Content-Length:
315
Content-Type:
application/x-amz-json-1.1
Date:
Mon, 17 Jul 2023 14:10:34 GMT
X-Amzn-Requestid:
bfd5a76a-87ae-40fc-89c6-aa25168fd38b


{"__type":"AccessDeniedException","Message":"User: arn:aws:sts::307767252032:assumed-role/AWSLabsUser-9Kne31nkMiYUHR5JMG9CEr/project_universe_player is not authorized to perform: cloud9:DescribeEnvironmentMemberships on resource: * because no session policy allows the cloud9:DescribeEnvironmentMemberships action"}
```