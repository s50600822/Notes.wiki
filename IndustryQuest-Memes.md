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


# 3. PCI DSS Compliant Logs Processing - Validation is broken
The validation would always fail, stating that Glue job isn't using encryption regardless of the fact it actually does.
<img width="1549" alt="Screenshot 2023-06-13 at 12 48 48 am" src="https://github.com/s50600822/Notes/assets/5586453/f1749223-5160-4978-8239-e93110f9f631">


# 4. Buy Now Pay Later as a Service - Auth Flow Config
There is NOTHING WRONG about the Authflow, but the Validation would always fail. 
<img width="2613" alt="Screenshot 2023-06-12 at 4 43 50 am" src="https://github.com/s50600822/Notes/assets/5586453/a8c451ab-1388-47a3-8ef9-2aa9813e7c77">



==========


                          (╯°□°）╯︵ ┻━┻


                                               ┻━┻︵ \(°□°)/ ︵ ┻━┻


![onion-head-flips-table](https://github.com/s50600822/Notes/assets/5586453/c3ac0602-07f0-4020-b288-055351190dba)

Suddenly Login is broken and there are ts files on the client side ... 
<img width="1806" alt="Screenshot 2023-06-14 at 5 34 50 am" src="https://github.com/s50600822/Notes/assets/5586453/71802720-0fa3-4bfe-a41a-6a748c3f7b81">

