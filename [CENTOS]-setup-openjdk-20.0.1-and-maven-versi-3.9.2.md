```
yum install java
```

```
java -version
```

```
yum install java-devel
```

```
wget https://download.oracle.com/java/20/latest/jdk-20_linux-x64_bin.rpm
yum -y install jdk-20_linux-x64_bin.rpm 
java --version
```

```
cd /usr/local/src
wget https://archive.apache.org/dist/maven/maven-3/3.9.2/binaries/apache-maven-3.9.2-bin.tar.gz
tar xf apache-maven-3.9.2-bin.tar.gz -C /usr/lib
```

```
nano /etc/profile
```

```
#### APACHE MAVEN ####
M2_HOME="/usr/lib/apache-maven-3.9.2"
export M2_HOME

M2="$M2_HOME/bin"
MAVEN_OPTS="-Xms256m -Xmx512m"
export M2 MAVEN_OPTS

PATH=$M2:$PATH
export PATH
```

```
. /etc/profile
env | grep M2
```

```
mvn -version
```
