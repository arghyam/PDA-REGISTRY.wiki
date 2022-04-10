Welcome to the PDA-REGISTRY wiki!
**GETTING STARTED**

**Prerequisites**

- Java - 8+
- ` `Git
- Maven 3.1.1(or newer)
- Neo4j - 3.5.3

**Maven setup - additional configuration**

**After installing maven**

Add this snippet to settings.xml in /conf

*<mirror> <id>central-secure</id> <url>https://repo.maven.apache.org/maven2</url> <mirrorOf>central</mirrorOf> </mirror>*


**Building the library**

1. git clone https://github.com/arghyam/PDA-REGISTRY.git
1. cd PDA-REGISTRY
1. git checkout patch/POC
1. sh configure-dependencies.sh(ubuntu/mac) OR bash configure-dependencies.sh(windows)
1. cd java
1. mvn clean install


**Update middleware/registry-middleware/authorization/src/main/java/io/opensaber/registry/authorization/KeyCloakServiceImpl.java**

**Example**

ssoUrl = "http://localhost:8080/auth/" # keycloak url

ssoRealm = "master"

publicKey = “Keycloak realm publicKey”


**Update database configuration in registry/src/main/resources/application.yml**

uri: ${connectionInfo\_uri:bolt://<neo4j host>:7687}

username: ${connectionInfo\_username:<neo4j username>}

password: ${connectionInfo\_password:<neo4j password>}


**Running as a jar file**

1. cd registry/target
1. java -jar registry.jar



