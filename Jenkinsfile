def registry = 'https://trialhmchr9.jfrog.io/'

pipeline {
    agent any

    environment {
        PATH = "/opt/maven/bin:$PATH"
    }

    stages {

        stage("build") {
            steps {
                echo "build started"
                sh 'mvn clean deploy -Dmaven.test.skip=true'
                echo "build completed"
             }
        }
        stage ("test") {
            steps {
                echo "test started"
                sh 'mvn surefire-report:report'
                echo "build completed"
             }
        }

        stage('SonarQube analysis') {
            environment {
                scannerHome = tool 'saidemy-sonar-scanner'
            }

            steps {
                withSonarQubeEnv('saidemy-sonarqube-server') {
                    sh "${scannerHome}/bin/sonar-scanner"
                }
            }
        }
            
         stage("Jar Publish") {
    steps {
        script {
            echo '<---------------- Jar Publish Started ---------------->'

            def server = Artifactory.newServer url: registry + "/artifactory", credentialsId: "Jfrog_credentials"

            def properties = "buildid=${env.BUILD_ID},commitid=${GIT_COMMIT}"

            def uploadSpec = """{
                "files": [
                    {
                        "pattern": "jarstaging/(*)",
                        "target": "pralay-libs-release-local/{1}",
                        "flat": "false",
                        "props": "${properties}",
                        "exclusions": [ "*.sha1", "*.md5" ]
                    }
                ]
            }"""

            def buildInfo = server.upload(uploadSpec)
            buildInfo.env.collect()
            server.publishBuildInfo(buildInfo)

            echo '<---------------- Jar Publish Ended ---------------->'
   

               }
           }
       }

    }
}
