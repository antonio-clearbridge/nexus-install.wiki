#Welcome to the nexus-install wiki!

What is Nexus?
A Nexus installation brings a repository manager (to store and retrieve build artifacts, like Maven and jcenter) for your company. So you can host your own repositories, but also use Nexus as a proxy for public repositories. With such a proxy the time to receive an artifact is reduced and it saves ﻿bandwidth. Nexus allows you to host your private build artifacts. Nexus is avaialable as commercial and Open Source distribution.

The most important dependency for the latest version of Nexus is Java 8, won't work with versions <8 or >8.
Check which version of java your server is currently using:
```
java -version```

To install java 8 on your Debian machine:
```
sudo add-apt-repository ppa:webupd8team/java
sudo apt update
sudo apt install oracle-java8-set-default
```

Once java is up and running is time to install the Nexus repository manager. In order to install the open source version of Nexus you need to visit Nexus OSS and download the TGZ version or the ZIP version. Currently the latest version is 3.13.0.
```
https://www.sonatype.com/download-oss-sonatype
```
To start Nexus, after extracting, the nexus script must be executed with a start parameter in the nexus folder:
`﻿﻿``
cd /NEXUS_FOLDER/nexus ./bin/nexus start
```
And in case you want to stop Nexus you just have to write stop instead of start:
```
﻿﻿cd /NEXUS_FOLDER/nexus ./bin/nexus stop
```

If you want to do all this from the command line (if you only have ssh access to the server for example)
```
wget http://download.sonatype.com/nexus/3/latest-unix.tar.gz
tar xvzf latest-unix.tar.gz
```

http://192.168.86.250:8081/

admin admin123

add new repo, explain how
allow redeploy



uploadArchives {
    repositories {
        mavenDeployer {
            repository(url: "http://192.168.86.250:8081/repository/testrepo/") {
                authentication(userName: "admin", password: "admin123")
                pom.groupId = "com.example.maventest"
                pom.artifactId = "myexample.maventest"
                pom.packaging = 'aar'
                pom.version = '0.0.2-SNAPSHOT'
            }
        }
    }
}

def credentials = [ userName: NEXUS_USERNAME, password: NEXUS_PASSWORD ] repository(url: "url",authentication:credentials) 


./gradlew clean build uploadArchives


FAILURE: Build failed with an exception.

* What went wrong:
Execution failed for task ':mylibrary:uploadArchives'.
> Could not publish configuration 'archives'
   > Failed to deploy artifacts: Could not transfer artifact com.example.test:myexample.test:aar:1.0.0 from/to remote (http://192.168.86.250:8081/repository/testrepo/): Failed to transfer file: http://192.168.86.250:8081/repository/testrepo/com/example/test/myexample.test/1.0.0/myexample.test-1.0.0.aar. Return code is: 400, ReasonPhrase: Repository version policy: SNAPSHOT does not allow version: 1.0.0.