## How to get latest build number from another job in jenkins pipeline

**> `def buildNumber = Jenkins.instance.getItem('jobName').lastSuccessfulBuild.number`**

> If you get a RejectedAccessException you will have to approve those methods, see In-process Script Approval

## Next