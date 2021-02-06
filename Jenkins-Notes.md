## How to get latest build number from another job in jenkins pipeline
```
def buildNumber = Jenkins.instance.getItem('jobName').lastSuccessfulBuild.number
```

If you get a RejectedAccessException you will have to approve those methods, see In-process Script Approval

***

## Jenkins Pipeline: Check status of another project last build
```
import groovy.json.JsonSlurper
def getJobStatus(String jobName){
  def request = httpRequest "https://<JENKINS_ADDRESS>/job/${jobName}/lastBuild/api/json"
  def requestJson = new JsonSlurper().parseText(request.getContent())
  return requestJson['result']
}
```

```
pipeline {    
   agent {
	node {
            label 'HostAgent'
        }
    }
    /*  tools {
              'com.cloudbees.jenkins.plugins.customtools.CustomTool' "sonnarqube scanner"
         }    */
    stages {        stage('Print status') {
            steps {
                script {
                    def job = jenkins.model.Jenkins.instance.getItemByFullName("Job name")
                    def result = job.getLastBuild().getResult().toString()
                    env.result = result
                }
                cleanWs()
                sh 'echo "The result printed inside shell : ${result}"'
                echo "The result printed outside shell: ${result}"
            }
        }
    }
}
```