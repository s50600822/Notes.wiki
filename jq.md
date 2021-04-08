

with

```
helm version
version.BuildInfo{Version:"v3.5.3", GitCommit:"041ce5a2c17a58be0fcd5f5e16fb3e7e95fea622", GitTreeState:"dirty", GoVersion:"go1.16"}
```

get all version of airflow

```
helm search repo  stable --versions -o json |jq '.[] | select(.name=="stable/airflow")'


{
  "name": "stable/airflow",
  "version": "7.13.3",
  "app_version": "1.10.12",
  "description": "DEPRECATED - please use: https://github.com/airflow-helm/charts/tree/main/charts/airflow"
}
{
  "name": "stable/airflow",
  "version": "7.13.2",
  "app_version": "1.10.12",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "7.13.1",
  "app_version": "1.10.12",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "7.13.0",
  "app_version": "1.10.12",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "7.12.1",
  "app_version": "1.10.12",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "7.12.0",
  "app_version": "1.10.12",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "7.11.4",
  "app_version": "1.10.12",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "7.11.3",
  "app_version": "1.10.12",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "7.11.2",
  "app_version": "1.10.12",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "7.11.1",
  "app_version": "1.10.12",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "7.11.0",
  "app_version": "1.10.12",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "7.10.1",
  "app_version": "1.10.12",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "7.10.0",
  "app_version": "1.10.12",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "7.9.0",
  "app_version": "1.10.12",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "7.8.0",
  "app_version": "1.10.12",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "7.7.0",
  "app_version": "1.10.10",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "7.6.0",
  "app_version": "1.10.10",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "7.5.0",
  "app_version": "1.10.10",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "7.4.1",
  "app_version": "1.10.10",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "7.4.0",
  "app_version": "1.10.10",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "7.3.0",
  "app_version": "1.10.10",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "7.2.0",
  "app_version": "1.10.10",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "7.1.6",
  "app_version": "1.10.10",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "7.1.5",
  "app_version": "1.10.10",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "7.1.4",
  "app_version": "1.10.10",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "7.1.3",
  "app_version": "1.10.10",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "7.1.2",
  "app_version": "1.10.10",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "7.1.1",
  "app_version": "1.10.10",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "7.1.0",
  "app_version": "1.10.10",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "7.0.1",
  "app_version": "1.10.10",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "7.0.0",
  "app_version": "1.10.10",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "6.10.4",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "6.9.4",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "6.9.3",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "6.9.2",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "6.9.1",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "6.9.0",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "6.8.1",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "6.8.0",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "6.7.3",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "6.7.2",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "6.7.1",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "6.7.0",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "6.6.1",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "6.6.0",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "6.5.1",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "6.5.0",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "6.4.0",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "6.3.1",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "6.3.0",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "6.2.1",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "6.1.1",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "6.1.0",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "6.0.2",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "6.0.1",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "6.0.0",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "5.2.5",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "5.2.4",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "5.2.3",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "5.2.2",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "5.2.1",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "5.2.0",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "5.1.0",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "5.0.0",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "4.10.0",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "4.9.0",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "4.8.0",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "4.7.0",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "4.6.0",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "4.5.0",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "4.4.3",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "4.4.1",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "4.4.0",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "4.3.1",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "4.3.0",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "4.2.0",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "4.1.5",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "4.1.4",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "4.1.3",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "4.1.2",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "4.1.1",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "4.1.0",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "4.0.9",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "4.0.8",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "4.0.7",
  "app_version": "1.10.4",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "4.0.6",
  "app_version": "1.10.3",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "4.0.5",
  "app_version": "1.10.3",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "4.0.4",
  "app_version": "1.10.3",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "4.0.3",
  "app_version": "1.10.3",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "4.0.2",
  "app_version": "1.10.3",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "4.0.1",
  "app_version": "1.10.3",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "4.0.0",
  "app_version": "1.10.3",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "3.0.6",
  "app_version": "1.10.3",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "3.0.5",
  "app_version": "1.10.3",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "3.0.4",
  "app_version": "1.10.3",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "3.0.3",
  "app_version": "1.10.3",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "3.0.2",
  "app_version": "1.10.3",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "3.0.1",
  "app_version": "1.10.2",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "3.0.0",
  "app_version": "1.10.2",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "2.8.8",
  "app_version": "1.10.2",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "2.8.7",
  "app_version": "1.10.2",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "2.8.6",
  "app_version": "1.10.2",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "2.8.5",
  "app_version": "1.10.2",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "2.8.4",
  "app_version": "1.10.2",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "2.8.3",
  "app_version": "1.10.2",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "2.8.2",
  "app_version": "1.10.2",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "2.8.1",
  "app_version": "1.10.2",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "2.8.0",
  "app_version": "1.10.2",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "2.7.1",
  "app_version": "1.10.2",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "2.7.0",
  "app_version": "1.10.2",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "2.6.0",
  "app_version": "1.10.2",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "2.5.0",
  "app_version": "1.10.2",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "2.4.4",
  "app_version": "1.10.0",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "2.4.3",
  "app_version": "1.10.0",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "2.4.2",
  "app_version": "1.10.0",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "2.4.1",
  "app_version": "1.10.0",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "2.4.0",
  "app_version": "1.10.0",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "2.3.0",
  "app_version": "1.10.0",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "2.2.1",
  "app_version": "1.10.0",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "2.2.0",
  "app_version": "1.10.0",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "2.1.0",
  "app_version": "1.10.0",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "2.0.2",
  "app_version": "1.10.0",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "2.0.1",
  "app_version": "1.10.0",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "2.0.0",
  "app_version": "1.10.0",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "1.0.1",
  "app_version": "1.10.0",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "1.0.0",
  "app_version": "1.10.0",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "0.17.4",
  "app_version": "1.10.0",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "0.17.3",
  "app_version": "1.10.0",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "0.17.2",
  "app_version": "1.10.0",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "0.17.1",
  "app_version": "1.10.0",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "0.17.0",
  "app_version": "1.10.0",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "0.16.0",
  "app_version": "1.10.0",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "0.15.0",
  "app_version": "1.10.0",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "0.14.0",
  "app_version": "1.10.0",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "0.13.0",
  "app_version": "1.10.0",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "0.12.0",
  "app_version": "1.10.0",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "0.11.0",
  "app_version": "1.10.0",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "0.10.0",
  "app_version": "1.10.0",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "0.9.1",
  "app_version": "1.10.0",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
{
  "name": "stable/airflow",
  "version": "0.9.0",
  "app_version": "1.10.0",
  "description": "Airflow is a platform to programmatically author, schedule and monitor workflows"
}
```