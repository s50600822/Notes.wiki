
List features
```
curl -H "Accept: application/json" -H "Content-Type: application/json" -H "Authorization: SSWS ${api_token}" "https://${yourOktaDomain}/api/v1/features" | jq '.[] | {name, status}'
```


All USER STATUS
https://developer.okta.com/docs/reference/api/users/#user-status



DELETE A USER
```
curl -v -X POST \
-H "Accept: application/json" \
-H "Content-Type: application/json" \
-H "Authorization: SSWS ${api_token}" \
"https://${yourOktaDomain}/api/v1/users/{id}/lifecycle/deactivate?sendEmail=false"



curl -v -X DELETE \
-H "Accept: application/json" \
-H "Content-Type: application/json" \
-H "Authorization: SSWS ${api_token}" \
"https://${yourOktaDomain}/api/v1/users/{id}?sendEmail=false"
```