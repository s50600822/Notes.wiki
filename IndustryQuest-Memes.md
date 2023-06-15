# 1. Securing a Banking Data Lake - Director has access(see the top right window), what is the check doing?

The check always fails regardless of the fact Director has access to the table and can query data as we can see from the screenshots.

<img width="2567" alt="Screenshot 2023-06-11 at 11 49 38 pm" src="https://github.com/s50600822/Notes/assets/5586453/f987c848-0d3b-4539-b60c-7dc78a64524b">
<img width="2515" alt="Screenshot 2023-06-13 at 10 16 14 pm" src="https://github.com/s50600822/Notes/assets/5586453/fe9e6785-8acb-4f1e-9b52-cc67dda49c56">

```

{
    "en_us_message": "The IAM user, director, is not granted permission to table bk_bankingdb_loandata in database bankingdb. Check permissions and try again.",
    "latest_version": 2,
    "validation_time": "2023-06-13T12:08:12.642556Z",
    "validation_uuid": "0db5225e-f90e-40e2-b0d4-c7bcc7f3dcb2",
    "content_version": "0.0.40",
    "skillpath_node_id": "1b48d482-1db5-4b16-b092-b46db4fcbe44",
    "message": "The IAM user, director, is not granted permission to table bk_bankingdb_loandata in database bankingdb. Check permissions and try again.",
    "start_time": "2023-06-13T12:08:08.219116Z",
    "state": "Failed"
}

```


validation full
```
:Authority:
player-progress.us-east-1.api.cloudquest.skillbuilder.aws
:Method:
OPTIONS
:Path:
/v1/playerprogress/assignments/1b48d482-1db5-4b16-b092-b46db4fcbe44/validate
:Scheme:
https
Accept:
*/*
Accept-Encoding:
gzip, deflate, br
Accept-Language:
en-AU,en-US;q=0.9,en;q=0.8
Access-Control-Request-Headers:
authorization,clientrequesttoken,content-type,content-version,frontend-version
Access-Control-Request-Method:
POST
Origin:
https://fsi.industryquest.skillbuilder.aws
Referer:
https://fsi.industryquest.skillbuilder.aws/
Sec-Fetch-Dest:
empty
Sec-Fetch-Mode:
cors
Sec-Fetch-Site:
same-site
User-Agent:
Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/114.0.0.0 Safari/537.36



Request URL:
https://player-progress.us-east-1.api.cloudquest.skillbuilder.aws/v1/playerprogress/assignments/1b48d482-1db5-4b16-b092-b46db4fcbe44/validate
Request Method:
POST
Status Code:
200
Remote Address:
18.67.111.82:443
Referrer Policy:
strict-origin-when-cross-origin
Access-Control-Allow-Origin:
https://fsi.industryquest.skillbuilder.aws
Access-Control-Expose-Headers:
system-time
Cache-Control:
no-cache, no-store, max-age=0, stale-if-error=0
Content-Length:
235
Content-Type:
application/json
Date:
Thu, 15 Jun 2023 00:19:40 GMT
System-Time:
1686788380317
Via:
1.1 3468af8a053b0ff241626aed87444af8.cloudfront.net (CloudFront)
X-Amz-Apigw-Id:
GiLcdHamoAMF96Q=
X-Amz-Cf-Id:
4iiOY55tsQCIDtLrC7Quter_1tNGEMdDe-MqEAWLyJLGfX-tgPMl2g==
X-Amz-Cf-Pop:
SYD62-P2
X-Amzn-Requestid:
35f9a1ab-7f7d-4b28-9002-92957ffc20d2
X-Amzn-Trace-Id:
Root=1-648a591c-747393021191c05825717e5b
X-Cache:
Miss from cloudfront
:Authority:
player-progress.us-east-1.api.cloudquest.skillbuilder.aws
:Method:
POST
:Path:
/v1/playerprogress/assignments/1b48d482-1db5-4b16-b092-b46db4fcbe44/validate
:Scheme:
https
Accept:
application/json
Accept-Encoding:
gzip, deflate, br
Accept-Language:
en-AU,en-US;q=0.9,en;q=0.8
Authorization:
Bearer eyJraWQiOiJ4VnM1Sk91UXNkOVgxVnN0N1p6VTBlM2hyUFloWXdqK0pPUHZiR0JrOFZNPSIsImFsZyI6IlJTMjU2In0.eyJhdF9oYXNoIjoiQkZUTzdBWlp5b0JvQ2ZpSTVJaUZ4ZyIsInN1YiI6Ijg3ZDE0MWIyLWUwMTUtNDFiYS1hM2JhLWRkOGU3M2MzODE5MSIsImVtYWlsX3ZlcmlmaWVkIjpmYWxzZSwiaXNzIjoiaHR0cHM6XC9cL2NvZ25pdG8taWRwLnVzLWVhc3QtMS5hbWF6b25hd3MuY29tXC91cy1lYXN0LTFfS2NYR050bFJZIiwiY29nbml0bzp1c2VybmFtZSI6IkxvZ2luV2l0aEFtYXpvbl9hbXpuMS5hY2NvdW50LkFFWDdJM1JPS0hRRE9DS1pZQ1k2T1VQQkFMNUEiLCJwdWJsaWNfcHJvdmlkZXJfbmFtZSI6IkxvZ2luV2l0aEFtYXpvbiIsImFjbF9lbWFpbF9hbGxvd2VkIjoidHJ1ZSIsIm9yaWdpbl9qdGkiOiJjNGNiMzYyMi0zYzhiLTQ1ZTMtOTM1YS0zZTE4NmMzODIxODkiLCJ2aWJlX3VzZXJfaWQiOiI5ZjZmNzMyZS0zYzc5LTRkOTMtOWZjMy0xZTM4MzE4YmEzODgiLCJhdWQiOiI0ZHNrNGFxcjJ1ZGo1cjhhMHR1bmtkNnJpbSIsImlkZW50aXRpZXMiOlt7InVzZXJJZCI6ImFtem4xLmFjY291bnQuQUVYN0kzUk9LSFFET0NLWllDWTZPVVBCQUw1QSIsInByb3ZpZGVyTmFtZSI6IkxvZ2luV2l0aEFtYXpvbiIsInByb3ZpZGVyVHlwZSI6IkxvZ2luV2l0aEFtYXpvbiIsImlzc3VlciI6bnVsbCwicHJpbWFyeSI6InRydWUiLCJkYXRlQ3JlYXRlZCI6IjE2Njk4Njc4MzU4ODAifV0sInRva2VuX3VzZSI6ImlkIiwiYXV0aF90aW1lIjoxNjg2NzgxNzUxLCJuYW1lIjoiSG9hIFBoYW4iLCJoYXRfaWQiOiI5OWYwZmFkNi05MjJmLTQyODEtOGE4ZS02MWMzOGU2ZTc4ZTQiLCJleHAiOjE2ODY3OTE5NTgsImlhdCI6MTY4Njc4ODM1OCwianRpIjoiMzQ1YmY0MDktODBjYy00NmNmLTg5OWYtMWQzZDU3ZTQ5YTI4IiwiZW1haWwiOiJzNTA2MDA4MjJAZ21haWwuY29tIn0.DINoYdQU_AzKkVqdJZEIoHdnSoCMXzHvz8IBxognFqfhVyTdzBwgdn8hK8AEGEu9py4PM9u9JUUaFIUGsE0EqFhKCgwmOmbzSzzoTr_G1h3ofTQtv3A1V3QrAlLYXUKG_zEUuEHai3ymS-wkZyLeGTFpuXDvGtSLyltemrr1WOmnuW2Ro8aF0ON8kqpk2EkqnFwHmrvjgjMCdMviieZRsNpPTwPrTd0rDmJOWZAplgF061zFtxYrkFcNWlkFobmgYfnmpw8Fi7jCRlMWGfvnYuLlJWWBLwVXytwr5A6s1xFyIs4T6I8Ciiu2oE0DMHFh5T5oRLbh6RMSdDtKIAMMfA
Clientrequesttoken:
9564b46d-7e1a-4064-b1c0-724c6f002a24
Content-Length:
27
Content-Type:
application/json
Content-Version:
0.0.42
Frontend-Version:
0.0.45
Origin:
https://fsi.industryquest.skillbuilder.aws
Referer:
https://fsi.industryquest.skillbuilder.aws/
Sec-Ch-Ua:
"Not.A/Brand";v="8", "Chromium";v="114", "Google Chrome";v="114"
Sec-Ch-Ua-Mobile:
?0
Sec-Ch-Ua-Platform:
"macOS"
Sec-Fetch-Dest:
empty
Sec-Fetch-Mode:
cors
Sec-Fetch-Site:
same-site
User-Agent:
Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/114.0.0.0 Safari/537.36

{input_1: "", input_2: ""}


{validation_uuid: "54567f71-74ac-4699-9d38-bd1eeb569117",…}
content_version
: 
"0.0.42"
latest_version
: 
1
skillpath_node_id
: 
"1b48d482-1db5-4b16-b092-b46db4fcbe44"
start_time
: 
"2023-06-15T00:19:40.270210Z"
state
: 
"Started"
validation_uuid
: 
"54567f71-74ac-4699-9d38-bd1eeb569117"





Request URL:
https://player-progress.us-east-1.api.cloudquest.skillbuilder.aws/v1/playerprogress/assignmentvalidation/54567f71-74ac-4699-9d38-bd1eeb569117/status
Request Method:
GET
Status Code:
200
Remote Address:
18.67.111.82:443
Referrer Policy:
strict-origin-when-cross-origin
Access-Control-Allow-Origin:
https://fsi.industryquest.skillbuilder.aws
Access-Control-Expose-Headers:
system-time
Cache-Control:
no-cache, no-store, max-age=0, stale-if-error=0
Content-Encoding:
gzip
Content-Length:
310
Content-Type:
application/json
Date:
Thu, 15 Jun 2023 00:19:41 GMT
System-Time:
1686788381672
Via:
1.1 3468af8a053b0ff241626aed87444af8.cloudfront.net (CloudFront)
X-Amz-Apigw-Id:
GiLcrHXnIAMF4xA=
X-Amz-Cf-Id:
yNcdfQqGh12tcCPd6Guux3k1pUOq-CKnYipXPyivEDXGkHozPUn9JQ==
X-Amz-Cf-Pop:
SYD62-P2
X-Amzn-Requestid:
29345743-47d4-40c9-9d54-0c8c46162543
X-Amzn-Trace-Id:
Root=1-648a591d-1674b53014f344f21b847b1d
X-Cache:
Miss from cloudfront
:Authority:
player-progress.us-east-1.api.cloudquest.skillbuilder.aws
:Method:
GET
:Path:
/v1/playerprogress/assignmentvalidation/54567f71-74ac-4699-9d38-bd1eeb569117/status
:Scheme:
https
Accept:
*/*
Accept-Encoding:
gzip, deflate, br
Accept-Language:
en-AU,en-US;q=0.9,en;q=0.8
Authorization:
Bearer eyJraWQiOiJ4VnM1Sk91UXNkOVgxVnN0N1p6VTBlM2hyUFloWXdqK0pPUHZiR0JrOFZNPSIsImFsZyI6IlJTMjU2In0.eyJhdF9oYXNoIjoiQkZUTzdBWlp5b0JvQ2ZpSTVJaUZ4ZyIsInN1YiI6Ijg3ZDE0MWIyLWUwMTUtNDFiYS1hM2JhLWRkOGU3M2MzODE5MSIsImVtYWlsX3ZlcmlmaWVkIjpmYWxzZSwiaXNzIjoiaHR0cHM6XC9cL2NvZ25pdG8taWRwLnVzLWVhc3QtMS5hbWF6b25hd3MuY29tXC91cy1lYXN0LTFfS2NYR050bFJZIiwiY29nbml0bzp1c2VybmFtZSI6IkxvZ2luV2l0aEFtYXpvbl9hbXpuMS5hY2NvdW50LkFFWDdJM1JPS0hRRE9DS1pZQ1k2T1VQQkFMNUEiLCJwdWJsaWNfcHJvdmlkZXJfbmFtZSI6IkxvZ2luV2l0aEFtYXpvbiIsImFjbF9lbWFpbF9hbGxvd2VkIjoidHJ1ZSIsIm9yaWdpbl9qdGkiOiJjNGNiMzYyMi0zYzhiLTQ1ZTMtOTM1YS0zZTE4NmMzODIxODkiLCJ2aWJlX3VzZXJfaWQiOiI5ZjZmNzMyZS0zYzc5LTRkOTMtOWZjMy0xZTM4MzE4YmEzODgiLCJhdWQiOiI0ZHNrNGFxcjJ1ZGo1cjhhMHR1bmtkNnJpbSIsImlkZW50aXRpZXMiOlt7InVzZXJJZCI6ImFtem4xLmFjY291bnQuQUVYN0kzUk9LSFFET0NLWllDWTZPVVBCQUw1QSIsInByb3ZpZGVyTmFtZSI6IkxvZ2luV2l0aEFtYXpvbiIsInByb3ZpZGVyVHlwZSI6IkxvZ2luV2l0aEFtYXpvbiIsImlzc3VlciI6bnVsbCwicHJpbWFyeSI6InRydWUiLCJkYXRlQ3JlYXRlZCI6IjE2Njk4Njc4MzU4ODAifV0sInRva2VuX3VzZSI6ImlkIiwiYXV0aF90aW1lIjoxNjg2NzgxNzUxLCJuYW1lIjoiSG9hIFBoYW4iLCJoYXRfaWQiOiI5OWYwZmFkNi05MjJmLTQyODEtOGE4ZS02MWMzOGU2ZTc4ZTQiLCJleHAiOjE2ODY3OTE5NTgsImlhdCI6MTY4Njc4ODM1OCwianRpIjoiMzQ1YmY0MDktODBjYy00NmNmLTg5OWYtMWQzZDU3ZTQ5YTI4IiwiZW1haWwiOiJzNTA2MDA4MjJAZ21haWwuY29tIn0.DINoYdQU_AzKkVqdJZEIoHdnSoCMXzHvz8IBxognFqfhVyTdzBwgdn8hK8AEGEu9py4PM9u9JUUaFIUGsE0EqFhKCgwmOmbzSzzoTr_G1h3ofTQtv3A1V3QrAlLYXUKG_zEUuEHai3ymS-wkZyLeGTFpuXDvGtSLyltemrr1WOmnuW2Ro8aF0ON8kqpk2EkqnFwHmrvjgjMCdMviieZRsNpPTwPrTd0rDmJOWZAplgF061zFtxYrkFcNWlkFobmgYfnmpw8Fi7jCRlMWGfvnYuLlJWWBLwVXytwr5A6s1xFyIs4T6I8Ciiu2oE0DMHFh5T5oRLbh6RMSdDtKIAMMfA
Content-Version:
0.0.42
Frontend-Version:
0.0.45
Origin:
https://fsi.industryquest.skillbuilder.aws
Referer:
https://fsi.industryquest.skillbuilder.aws/
Sec-Ch-Ua:
"Not.A/Brand";v="8", "Chromium";v="114", "Google Chrome";v="114"
Sec-Ch-Ua-Mobile:
?0
Sec-Ch-Ua-Platform:
"macOS"
Sec-Fetch-Dest:
empty
Sec-Fetch-Mode:
cors
Sec-Fetch-Site:
same-site
User-Agent:
Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/114.0.0.0 Safari/537.36

{
    "en_us_message": "The IAM user, director, is not granted permission to table bk_bankingdb_loandata in database bankingdb. Check permissions and try again.",
    "latest_version": 2,
    "validation_time": "2023-06-15T00:19:41.541516Z",
    "validation_uuid": "54567f71-74ac-4699-9d38-bd1eeb569117",
    "content_version": "0.0.42",
    "skillpath_node_id": "1b48d482-1db5-4b16-b092-b46db4fcbe44",
    "message": "The IAM user, director, is not granted permission to table bk_bankingdb_loandata in database bankingdb. Check permissions and try again.",
    "start_time": "2023-06-15T00:19:40.270210Z",
    "state": "Failed"
}
```