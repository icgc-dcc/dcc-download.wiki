# How to set up cumulus

0. Set up the server on cumulus using the web api at **https:///cumulus.oicr.on.ca/**

```
    a. Create a cumulus server with running Debian 9.
    b. Give it the "microservice" security policy (ie. allow ports 8080, 8443, etc.)
    c. Give it a floating IP address, and put the hostname & IP address into your /etc/hosts file
    d. eg. `echo 10.30.134.150 test-hdfs >> /etc/hosts``
    e. Create a key for server, copy the private key into a file eg. ~/ssh/hdfs
```

1. Set a variable hostname with the name of the host
`hostname=test-hdfs`
1. Set variable keyfile with the location of the private key file in step 0.
`keyfile=~/ ssh/test-hdfs`
1. Log in using ssh:`ssh -i ${keyfile} debian@${hostname}`
1. Install mongodb: `sudo apt install mongodb`, Y
1. Install Java `sudo apt install openjdk-8-jre`, Y
1. `exit`
1. Download & build portal server locally, copy tarball to cumulus

```
git clone git@github.com:icgc-dcc/dcc-portal
cd dcc-portal
mvn clean package
cd dcc-portal-server
scp -i ${keyfile} target/*.tar.gz debian@${hostname}:.
```

8. Download & build download server, copy it to cumulus

```
git clone git@github.com:icgc-dcc/dcc-download
cd dcc-download
mvn clean package
cd dcc-download-server
scp -i ${keyfile} target/*.tar.gz debian@${hostname}:.
```

9. Log into the server: `ssh -i ${keyfile} debian@${hostname}`
10. Untar files

```
for t in *.tar.gz
    do tar xf $t && rm $t
done
```

11. Make symlinks

```
ln -s dcc-download-server* download
ln -s dcc-portal-server* portal'
```

12. Start the services

```
export HADOOP_USER_NAME=hdfs
cd download
bin/dcc-download-server start
cd
cd portal
bin/dcc-portal-server start
```

13. Go to the web site in the browser (& accept the self-signed certificate) eg. `firefox $hostname:8080/releases`