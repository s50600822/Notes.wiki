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


# 2. Investing Research Content Distribution - Invalid value for Cognito Domain

The lab asks that user config Congito domain with a String that would be INVALID for domain name. The provided String would always contain a '$'.

<img width="1812" alt="InvestingResearchContent_IndustryQuest" src="https://github.com/s50600822/Notes/assets/5586453/81c9c20d-3017-4194-9939-a367ee0fd281">

The lab user does NOT have the perm to update ParameterStore.
The script that will make use of this value is also broken, below was what expected:
<img width="1401" alt="Screenshot 2023-06-13 at 11 29 20 pm" src="https://github.com/s50600822/Notes/assets/5586453/d72838c4-0de3-4f25-a74a-79a0c6ef98eb">

What actually will happen: the IAM have no permission to describe-key-pairs (a step inside generate_config.sh)
It is possible to set other variables by yourself but ultimately the app.py requires the key.pem to run.

<img width="1308" alt="Screenshot 2023-06-13 at 11 29 41 pm" src="https://github.com/s50600822/Notes/assets/5586453/7620ee32-4d45-427d-a396-91fab41cb2b1">




# 3. Buy Now Pay Later as a Service - Auth Flow Config
There is NOTHING WRONG about the Authflow, but the Validation would always fail. 
<img width="2613" alt="Screenshot 2023-06-12 at 4 43 50 am" src="https://github.com/s50600822/Notes/assets/5586453/a8c451ab-1388-47a3-8ef9-2aa9813e7c77">
bnpluser2 can auth with specified password and query credit
<img width="1294" alt="Screenshot 2023-06-15 at 5 33 28 am" src="https://github.com/s50600822/Notes/assets/5586453/55b5c371-9fbc-43e4-81e9-cc0c5cd29319">

```
Request URL:
https://player-progress.us-east-1.api.cloudquest.skillbuilder.aws/v1/playerprogress/assignments/cc3562d4-83aa-4836-9f35-b6dce45f78d6/validate
Request Method:
OPTIONS
Status Code:
204
Remote Address:
18.67.111.49:443
Referrer Policy:
strict-origin-when-cross-origin
:Authority:
player-progress.us-east-1.api.cloudquest.skillbuilder.aws
:Method:
OPTIONS
:Path:
/v1/playerprogress/assignments/cc3562d4-83aa-4836-9f35-b6dce45f78d6/validate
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
https://player-progress.us-east-1.api.cloudquest.skillbuilder.aws/v1/playerprogress/assignments/cc3562d4-83aa-4836-9f35-b6dce45f78d6/validate
Request Method:
POST
Status Code:
200
Remote Address:
18.67.111.49:443
Referrer Policy:
strict-origin-when-cross-origin
:Authority:
player-progress.us-east-1.api.cloudquest.skillbuilder.aws
:Method:
POST
:Path:
/v1/playerprogress/assignments/cc3562d4-83aa-4836-9f35-b6dce45f78d6/validate
:Scheme:
https
Accept:
application/json
Accept-Encoding:
gzip, deflate, br
Accept-Language:
en-AU,en-US;q=0.9,en;q=0.8
Authorization:
Bearer eyJraWQiOiJ4VnM1Sk91UXNkOVgxVnN0N1p6VTBlM2hyUFloWXdqK0pPUHZiR0JrOFZNPSIsImFsZyI6IlJTMjU2In0.eyJhdF9oYXNoIjoiNUR6VGZTNTE0ZGlvMmFQaE91aUZoQSIsInN1YiI6Ijg3ZDE0MWIyLWUwMTUtNDFiYS1hM2JhLWRkOGU3M2MzODE5MSIsImVtYWlsX3ZlcmlmaWVkIjpmYWxzZSwiaXNzIjoiaHR0cHM6XC9cL2NvZ25pdG8taWRwLnVzLWVhc3QtMS5hbWF6b25hd3MuY29tXC91cy1lYXN0LTFfS2NYR050bFJZIiwiY29nbml0bzp1c2VybmFtZSI6IkxvZ2luV2l0aEFtYXpvbl9hbXpuMS5hY2NvdW50LkFFWDdJM1JPS0hRRE9DS1pZQ1k2T1VQQkFMNUEiLCJwdWJsaWNfcHJvdmlkZXJfbmFtZSI6IkxvZ2luV2l0aEFtYXpvbiIsImFjbF9lbWFpbF9hbGxvd2VkIjoidHJ1ZSIsIm9yaWdpbl9qdGkiOiI2YTBiZjY5Mi0xYzcyLTQyNzAtOGZjZi05OTcxZTE5OTU2YjYiLCJ2aWJlX3VzZXJfaWQiOiI5ZjZmNzMyZS0zYzc5LTRkOTMtOWZjMy0xZTM4MzE4YmEzODgiLCJhdWQiOiI0ZHNrNGFxcjJ1ZGo1cjhhMHR1bmtkNnJpbSIsImlkZW50aXRpZXMiOlt7InVzZXJJZCI6ImFtem4xLmFjY291bnQuQUVYN0kzUk9LSFFET0NLWllDWTZPVVBCQUw1QSIsInByb3ZpZGVyTmFtZSI6IkxvZ2luV2l0aEFtYXpvbiIsInByb3ZpZGVyVHlwZSI6IkxvZ2luV2l0aEFtYXpvbiIsImlzc3VlciI6bnVsbCwicHJpbWFyeSI6InRydWUiLCJkYXRlQ3JlYXRlZCI6IjE2Njk4Njc4MzU4ODAifV0sInRva2VuX3VzZSI6ImlkIiwiYXV0aF90aW1lIjoxNjg2NzU5NDIyLCJuYW1lIjoiSG9hIFBoYW4iLCJoYXRfaWQiOiI5OWYwZmFkNi05MjJmLTQyODEtOGE4ZS02MWMzOGU2ZTc4ZTQiLCJleHAiOjE2ODY3NzUwMjUsImlhdCI6MTY4Njc3MTQyNSwianRpIjoiN2NkNDcwNWYtNGQ2My00M2NmLTlmNDUtODdmMjYwZGJjMTNkIiwiZW1haWwiOiJzNTA2MDA4MjJAZ21haWwuY29tIn0.RwKl4PVJGPyEnke1evI80y1nNpzDeTfepkRBlbC-O0fW4JeH1u6pBIBkbDSmp3VYxmzJystCxqaLrZm6pwlOW5j0_fFGsOfe-1cbjgEAKlLHWSksoTyvI1GcTBXdjamj50vatAW9tKhnhpdbQ7Pbjnr1HOhGIxSJcnnek7QGXQ2H0dwxymrLbo4pVvXapjVuZmBdrro6ySIoylAIWvr1Nt3ZUJaYHIEvwIU5gkx511OAjUe9bxOn3pdIVIDpuoFO0S-M58fIzjeodLpm5q4y9VIEB7x6LGQBwyzAkwoIk9cQSZ-4g0viV17GubsUC9VYZgu5GIPU0y_3tce_01uVxA
Clientrequesttoken:
6cb5715f-c96f-49f4-bc9c-a44fbcdc337b
Content-Length:
56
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


Request URL:
https://player-progress.us-east-1.api.cloudquest.skillbuilder.aws/v1/playerprogress/assignmentvalidation/4b388206-ffdf-48b5-979f-ee86e0ad3443/status
Request Method:
OPTIONS
Status Code:
204
Remote Address:
18.67.111.49:443
Referrer Policy:
strict-origin-when-cross-origin
:Authority:
player-progress.us-east-1.api.cloudquest.skillbuilder.aws
:Method:
OPTIONS
:Path:
/v1/playerprogress/assignmentvalidation/4b388206-ffdf-48b5-979f-ee86e0ad3443/status
:Scheme:
https
Accept:
*/*
Accept-Encoding:
gzip, deflate, br
Accept-Language:
en-AU,en-US;q=0.9,en;q=0.8
Access-Control-Request-Headers:
authorization,content-version,frontend-version
Access-Control-Request-Method:
GET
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
https://player-progress.us-east-1.api.cloudquest.skillbuilder.aws/v1/playerprogress/assignmentvalidation/4b388206-ffdf-48b5-979f-ee86e0ad3443/status
Request Method:
GET
Status Code:
200
Remote Address:
18.67.111.49:443
Referrer Policy:
strict-origin-when-cross-origin
:Authority:
player-progress.us-east-1.api.cloudquest.skillbuilder.aws
:Method:
GET
:Path:
/v1/playerprogress/assignmentvalidation/4b388206-ffdf-48b5-979f-ee86e0ad3443/status
:Scheme:
https
Accept:
*/*
Accept-Encoding:
gzip, deflate, br
Accept-Language:
en-AU,en-US;q=0.9,en;q=0.8
Authorization:
Bearer eyJraWQiOiJ4VnM1Sk91UXNkOVgxVnN0N1p6VTBlM2hyUFloWXdqK0pPUHZiR0JrOFZNPSIsImFsZyI6IlJTMjU2In0.eyJhdF9oYXNoIjoiNUR6VGZTNTE0ZGlvMmFQaE91aUZoQSIsInN1YiI6Ijg3ZDE0MWIyLWUwMTUtNDFiYS1hM2JhLWRkOGU3M2MzODE5MSIsImVtYWlsX3ZlcmlmaWVkIjpmYWxzZSwiaXNzIjoiaHR0cHM6XC9cL2NvZ25pdG8taWRwLnVzLWVhc3QtMS5hbWF6b25hd3MuY29tXC91cy1lYXN0LTFfS2NYR050bFJZIiwiY29nbml0bzp1c2VybmFtZSI6IkxvZ2luV2l0aEFtYXpvbl9hbXpuMS5hY2NvdW50LkFFWDdJM1JPS0hRRE9DS1pZQ1k2T1VQQkFMNUEiLCJwdWJsaWNfcHJvdmlkZXJfbmFtZSI6IkxvZ2luV2l0aEFtYXpvbiIsImFjbF9lbWFpbF9hbGxvd2VkIjoidHJ1ZSIsIm9yaWdpbl9qdGkiOiI2YTBiZjY5Mi0xYzcyLTQyNzAtOGZjZi05OTcxZTE5OTU2YjYiLCJ2aWJlX3VzZXJfaWQiOiI5ZjZmNzMyZS0zYzc5LTRkOTMtOWZjMy0xZTM4MzE4YmEzODgiLCJhdWQiOiI0ZHNrNGFxcjJ1ZGo1cjhhMHR1bmtkNnJpbSIsImlkZW50aXRpZXMiOlt7InVzZXJJZCI6ImFtem4xLmFjY291bnQuQUVYN0kzUk9LSFFET0NLWllDWTZPVVBCQUw1QSIsInByb3ZpZGVyTmFtZSI6IkxvZ2luV2l0aEFtYXpvbiIsInByb3ZpZGVyVHlwZSI6IkxvZ2luV2l0aEFtYXpvbiIsImlzc3VlciI6bnVsbCwicHJpbWFyeSI6InRydWUiLCJkYXRlQ3JlYXRlZCI6IjE2Njk4Njc4MzU4ODAifV0sInRva2VuX3VzZSI6ImlkIiwiYXV0aF90aW1lIjoxNjg2NzU5NDIyLCJuYW1lIjoiSG9hIFBoYW4iLCJoYXRfaWQiOiI5OWYwZmFkNi05MjJmLTQyODEtOGE4ZS02MWMzOGU2ZTc4ZTQiLCJleHAiOjE2ODY3NzUwMjUsImlhdCI6MTY4Njc3MTQyNSwianRpIjoiN2NkNDcwNWYtNGQ2My00M2NmLTlmNDUtODdmMjYwZGJjMTNkIiwiZW1haWwiOiJzNTA2MDA4MjJAZ21haWwuY29tIn0.RwKl4PVJGPyEnke1evI80y1nNpzDeTfepkRBlbC-O0fW4JeH1u6pBIBkbDSmp3VYxmzJystCxqaLrZm6pwlOW5j0_fFGsOfe-1cbjgEAKlLHWSksoTyvI1GcTBXdjamj50vatAW9tKhnhpdbQ7Pbjnr1HOhGIxSJcnnek7QGXQ2H0dwxymrLbo4pVvXapjVuZmBdrro6ySIoylAIWvr1Nt3ZUJaYHIEvwIU5gkx511OAjUe9bxOn3pdIVIDpuoFO0S-M58fIzjeodLpm5q4y9VIEB7x6LGQBwyzAkwoIk9cQSZ-4g0viV17GubsUC9VYZgu5GIPU0y_3tce_01uVxA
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
    "en_us_message": "The authentication flows configuration for the Amazon Cognito user pool client is \nincorrect. Review the Practice steps and try again.",
    "latest_version": 2,
    "validation_time": "2023-06-14T19:37:19.471300Z",
    "validation_uuid": "4b388206-ffdf-48b5-979f-ee86e0ad3443",
    "content_version": "0.0.42",
    "skillpath_node_id": "cc3562d4-83aa-4836-9f35-b6dce45f78d6",
    "message": "The authentication flows configuration for the Amazon Cognito user pool client is \nincorrect. Review the Practice steps and try again.",
    "start_time": "2023-06-14T19:37:18.477169Z",
    "state": "Failed"
}
```
