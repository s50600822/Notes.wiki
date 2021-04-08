

with

```
helm version
version.BuildInfo{Version:"v3.5.3", GitCommit:"041ce5a2c17a58be0fcd5f5e16fb3e7e95fea622", GitTreeState:"dirty", GoVersion:"go1.16"}
```

get all version of airflow

```
helm search repo  stable --versions -o json |jq '.[] | select(.name=="stable/airflow")'
```