```
docker run --rm --name conductor --rm -p 5006:5005  -p 9000:8080 -p 5000:5000  -edb=memory -eworkflow.elasticsearch.instanceType=memory -eloadSample=false kayosportsau/netflixconductor:all-2019.0.108

docker run -d --rm --name elasticsearch -p 9200:9200 -p 9300:9300 -e discovery.type=single-node -e http.cors.enabled=true -e http.cors.allow-origin=http://localhost:1358,http://127.0.0.1:1358 -e http.cors.allow-headers=X-Requested-With,X-Auth-Token,Content-Type,Content-Length,Authorization -e http.cors.allow-credentials=true docker.elastic.co/elasticsearch/elasticsearch-oss:7.0.1

docker run -ePOSTGRES_PASSWORD=mydb -ePOSTGRES_USER=mydb -e POSTGRES_DB=mydb -p 5432:5432 -i --rm postgres
docker run -e MYSQL_ROOT_PASSWORD=conductor -eMYSQL_DATABASE=conductor -eMYSQL_USER=conductor -eMYSQL_PASSWORD=conductor  mysql:5.6
```