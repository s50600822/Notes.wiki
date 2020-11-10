
`helm repo add elastic https://helm.elastic.co`
`helm install elasticsearch elastic/elasticsearch -n es --set replicas=1 --set minimumMasterNodes=1 --set resources.requests.memory=1Gi  --set volumeClaimTemplate.resources.requests.storage=20Gi`