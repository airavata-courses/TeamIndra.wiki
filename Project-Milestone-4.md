#Project Milestone-4
#Instructions for code compilation 
Checkout code from milestone 4 branch from https://github.com/airavata-courses/TeamIndra/tree/master/Gateway%20Web%20Service

Enter the following details in the config.properties file. It can be found in Gateway Web Service/src/main/resources/config.properties
 
**Connection parameters**

    
     host.username= {Enter your Username}
     sshkey.key_path= {Physical path to the sshkey}
     bigred.sshkey.key_path = {big red ssh key path}
     sshkey.passphrase= {Passphrase for the sshkey}
     bigred.sshkey.passphrase={Passphrase for big red}

Adding users (Optional)
You can edit file Gateway Web Service/src/main/webapp/WEB-INF/spring/spring-security.xml to add more users. Use the username and password specified here to login to UI.

#Building WAR file 
go to directory Gateway Web Service
Run following commands:
mvn clean
mvn package

You will find the generated war file in directory 
 Gateway Web Service/target with name indra-1.0.0-BUILD-SNAPSHOT.war

#deploying the WAR
  
Database setup:
Install mysql server. Use schema present in  Gateway Web Service/src/main/resources/scripts/db/schema.sql to create initial database.

Install Apache tomcat server. Copy  indra-1.0.0-BUILD-SNAPSHOT.war file to webapp folder. Restart the tomcat. You can run the application on server and use the form hosted on
[http://localhost:8080/indra/](http://localhost:8080/indra/) to schedule job. 

#Sample input files for GROMACS
We have uploaded some sample input files to git. You can find them at https://github.com/airavata-courses/TeamIndra/tree/master/sample%20input%20files

Upload .tpr file first from the UI. On success you can schedule the job using the form provided.

###Enter the details as shown below : 

![](https://www.dropbox.com/s/yb2pe2cw17xkvgy/Form.PNG?raw=1)

###Upon successful submission of the job , you will get the job ID. 

![](https://www.dropbox.com/s/lsaykk5hpgjyqao/Form_2.PNG?raw=1) 

**You can use the job ID to monitor the status of the job using the Get Status section . Similarly, you can also cancel a scheduled job using the Cancel job section.**

The page will also display the status of already submitted jobs. 


#Selecting host to run the job
From UI you can select the host on which to run the job. It can be BigRed or Karst.

#Database schema information
Database schema is named as scigw which has single tables called job_details. It holds following information
UUID = UUID for job
JOBID = job id on bigred or karst
WALLTIME = expected execution time
EMAIL = email to send results
job_status = job status
submit_time = submit time of job
username = web username 
jobname = job name
local_path = local path of downloaded files
hostname= bigred2 or karst