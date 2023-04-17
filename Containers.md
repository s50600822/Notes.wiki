Amazon Linux
```
cat /etc/os-release
NAME="Amazon Linux"
VERSION="2"
ID="amzn"
ID_LIKE="centos rhel fedora"
VERSION_ID="2"
PRETTY_NAME="Amazon Linux 2"
ANSI_COLOR="0;33"
CPE_NAME="cpe:2.3:o:amazon:amazon_linux:2"
HOME_URL="https://amazonlinux.com/"
```


JDK Secured
```
eclipse-temurin:11-jdk-focal
```

To fuck with the network
```
docker run -it  --privileged --cap-drop=ALL --cap-add=NET_BIND_SERVICE --cap-add=NET_ADMIN eclipse-temurin:11-jdk-focal bash

apt-get update && apt-get install -y net-tools
ifconfig -a

apt-get install -y iptables

#simulate firewall dropping
iptables -A OUTPUT -p tcp --dport 443 -d services.gradle.org  -j DROP
iptables -A OUTPUT -p tcp --dport 443 -d github.com -j DROP

iptables -A OUTPUT -p tcp --dport 443 -d github.com -m string --string "/s50600822/conductor/tree/main" --algo bm -j DROP

```
