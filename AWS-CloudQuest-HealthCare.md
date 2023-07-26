# Analytic With Wearable Medical Devices
The resources for the lab is missing from S3
<img width="1198" alt="Screenshot 2023-07-26 at 11 45 23 am" src="https://github.com/s50600822/Notes/assets/5586453/c2f03132-1b67-4806-a5d9-c6a6e4ceb2db">

wearable-heart-monitor.zip is missing from bucket wearable-heart-monitor-data-*
<img width="1180" alt="Screenshot 2023-07-26 at 11 45 05 am" src="https://github.com/s50600822/Notes/assets/5586453/6409a18e-b524-4e85-9999-fc1dd9625f27">


# Emmergency Care With Connected Ambulance
No Cloud9 was provisioned for this lab and lab users don't have permission to create one. There is a Cloudformation stack that seemingly mean to create Cloud9 - aws-cloud9-connected-ambulance - however it only creates EC2 and SecurityGroup.
<img width="1379" alt="Screenshot 2023-07-26 at 6 03 19 am" src="https://github.com/s50600822/Notes/assets/5586453/aabe2c7a-49f1-41db-9744-6fa147160560">

<img width="1381" alt="Screenshot 2023-07-26 at 6 03 05 am" src="https://github.com/s50600822/Notes/assets/5586453/3363a6ed-1812-4c90-a646-d9d775662c17">


# Remediate HIPPA Findings

AWSConfigRemediation-DisablePublicAccessToRDSInstance has a validation on input DbiResourceId, that the id has to start with "db-", which our db is not "patientdata" is what provisioned. The LabUser has no permission to edit the RDSId or clone the Remediation document to change the validation.

<img width="1315" alt="Screenshot 2023-07-26 at 2 33 14 am" src="https://github.com/s50600822/Notes/assets/5586453/4dfff8f0-3bf7-48c3-81a4-92c7e0095cd8">

<img width="1349" alt="Screenshot 2023-07-26 at 2 32 39 am" src="https://github.com/s50600822/Notes/assets/5586453/00804ed6-19e2-4cf1-9deb-30bc10eb6ca7">


<img width="1362" alt="Screenshot 2023-07-26 at 2 42 05 am" src="https://github.com/s50600822/Notes/assets/5586453/e669c60e-4894-4f44-a42c-585972c7871d">



Error Response:
```
{
    "payload": {
        "remediationExecutionStatuses": [
            {
                "resourceKey": {
                    "resourceType": "AWS::RDS::DBInstance",
                    "resourceId": "db-TAL4A76GQY4LGPPLATGBY4LPWA"
                },
                "state": "FAILED",
                "stepDetails": [
                    {
                        "name": "Initialization",
                        "state": "FAILED",
                        "errorMessage": "Invalid execution parameters sent to Systems Automation. Parameter \"DbiResourceId\" has value \"patientdata\" not matching \"db-[A-Z0-9]{26}\".",
                        "startTime": "2023-07-25T16:22:59.033Z",
                        "stopTime": "2023-07-25T16:22:59.033Z"
                    }
                ],
                "invocationTime": "2023-07-25T16:22:59.033Z",
                "lastUpdatedTime": "2023-07-25T16:22:59.035Z"
            }
        ],
        "sdkResponseMetadata": {
            "metadata": {
                "AWS_REQUEST_ID": "b89745a1-4798-4e30-bc97-090079a94f85"
            }
        },
        "sdkHttpMetadata": {
            "allHeaders": {
                "Strict-Transport-Security": [
                    "max-age\u003d86400"
                ],
                "x-amzn-RequestId": [
                    "b89745a1-4798-4e30-bc97-090079a94f85"
                ],
                "Content-Length": [
                    "499"
                ],
                "Date": [
                    "Tue, 25 Jul 2023 16:25:17 GMT"
                ],
                "Content-Type": [
                    "application/x-amz-json-1.1"
                ]
            },
            "httpHeaders": {
                "Content-Length": "499",
                "Content-Type": "application/x-amz-json-1.1",
                "Date": "Tue, 25 Jul 2023 16:25:17 GMT",
                "Strict-Transport-Security": "max-age\u003d86400",
                "x-amzn-RequestId": "b89745a1-4798-4e30-bc97-090079a94f85"
            },
            "httpStatusCode": 200
        }
    },
    "message": null,
    "errorCode": null,
    "statusCode": "OK"
}
```

# Insights with Amazon HealthLake
The step where we need to grant Quicksight permission to datalake is broken, the UI will not prompt any value for auto-complete and won't let you input anything. I tried to edit page source of the field to submit but it didn't work either.

<img width="1097" alt="Screenshot 2023-07-25 at 10 41 12 pm" src="https://github.com/s50600822/Notes/assets/5586453/2996dc3f-3b6f-4d1e-9842-d885598fad08">


![Screenshot 2023-07-25 at 10 15 42 pm](https://github.com/s50600822/Notes/assets/5586453/ceca303a-15d7-4869-9eb7-c6802a41af5a)


<img width="1390" alt="Screenshot 2023-07-25 at 10 15 27 pm" src="https://github.com/s50600822/Notes/assets/5586453/480537e1-82cd-4452-81ac-de6e254f3704">
