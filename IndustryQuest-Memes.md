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