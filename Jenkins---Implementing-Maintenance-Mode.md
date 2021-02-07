We have:
Job_DB_UpdateStat, Job_FlameTest, Job_App_Deployment, Job_DB_Deployment

Job_MaintenanceDB and Job_MaintenanceDeployment

DB_UpdateStat and FlameTest jobs are configured run "Build periodically"

When **Job_DB_UpdateStat** and **Job_FlameTest** are running, we cannot execute **App_Deployment** or **DB_Deployment**.
When we want run **App_Deployment** or **DB_Deployment**, we cannot have **DB_UpdateStat** or **FlameTest** to be executed.

Now, this is how we do this dependence
We have **MaintenanceDB** and **MaintenanceDeployment** jobs, which is just a simple pipeline job with following config:
1. ![](https://github.com/varnar/jenkins/blob/main/2021-02-06%2015_56_20-Maintenance-pipeline%20Config%20%5BJenkins%5D%20%E2%80%94%20Mozilla%20Firefox.png)
2. ![](https://github.com/varnar/jenkins/blob/main/2021-02-06%2015_57_39-Maintenance-pipeline%20Config%20%5BJenkins%5D%20%E2%80%94%20Mozilla%20Firefox.png)

Now for when we do **DB Deployment** or **App Deployment**, we need to run **Job_DB_Deployment**, but we dont want **Job_DB_UpdateStat** and  **Job_FlameTest** to be executed
For this we need to add in **Job_DB_UpdateStat**, **Job_FlameTest** following option:
![](https://github.com/varnar/jenkins/blob/main/2021-02-06%2016_04_24-FreeStile%20Config%20%5BJenkins%5D%20%E2%80%94%20Mozilla%20Firefox.png)


So, now when last build result of **Job_MaintenanceDB** or **Job_MaintenanceDeployment** are FAILURE, it will block the next execution of **Job_DB_UpdateStat** or **Job_FlameTest**

This can be also implemented for Jenkins update/upgrade, when you dont want any job running, even you release from shutdown mode.
Until you dont run your test job and make sure that Jenkins is working with your test job requirements

Example:
![](https://github.com/varnar/jenkins/blob/main/2021-02-07%2007_56_46-.png)
![](https://github.com/varnar/jenkins/blob/main/2021-02-07%2007_58_56-Dashboard%20%5BJenkins%5D%20%E2%80%94%20Mozilla%20Firefox.png)
![](https://github.com/varnar/jenkins/blob/main/2021-02-07%2008_02_51-Dashboard%20%5BJenkins%5D%20%E2%80%94%20Mozilla%20Firefox.png)
![](https://github.com/varnar/jenkins/blob/main/2021-02-07%2008_04_03-Job_With_Parameters-pipeline%20%5BJenkins%5D%20%E2%80%94%20Mozilla%20Firefox.png)
![](https://github.com/varnar/jenkins/blob/main/2021-02-07%2008_03_05-Job_With_Parameters-pipeline%20%5BJenkins%5D%20%E2%80%94%20Mozilla%20Firefox.png)