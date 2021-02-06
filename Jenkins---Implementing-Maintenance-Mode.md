You have:
Job_DB_UpdateStat, Job_FlameTest, Job_App_Deployment, Job_DB_Deployment

Job_MaintenanceDB and Job_MaintenanceDeployment

DB_UpdateStat and FlameTest jobs are configured run "Build periodically"

When Job_DB_UpdateStat and Job_FlameTest are running, we cannot have App_Deployment or DB_Deployment running.
When we want run App_Deployment or DB_Deployment, we cannot have DB_UpdateStat or FlameTest to be executed.

Now, this is how we do this dependence
We have MaintenanceDB and MaintenanceDeployment jobs, which is just a simple job with following config:
1. 
