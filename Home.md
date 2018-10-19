Welcome to the nexus-install wiki!

# needs java8 to work
sudo add-apt-repository ppa:webupd8team/java
sudo apt update
sudo apt install oracle-java8-set-default
#wget https://download.sonatype.com/nexus/nexus-professional-bundle-latest.tar.gz
wget http://download.sonatype.com/nexus/3/latest-unix.tar.gz
tar xvzf latest-unix.tar.gz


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