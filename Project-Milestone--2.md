#Project Milestone-2

#Instructions for code compilation 
Checkout code from milestone 4 branch from https://github.com/airavata-courses/TeamIndra/tree/master/Gateway%20Web%20Service

Enter the following details in the config.properties file. It can be found in Gateway Web Service/src/main/resources/config.properties
 
**Connection parameters**

     host.url=karst.uits.iu.edu
     host.username= {Enter your Username}
     sshkey.key_path= {Physical path to the sshkey}
     sshkey.passphrase= {Passphrase for the sshkey}


#Building WAR file 
go to directory Gateway Web Service
Run following commands:
mvn clean
mvn package

You will find the generated war file in directory 
 Gateway Web Service/target with name indra-1.0.0-BUILD-SNAPSHOT.war

#deploying the WAR
  
Install Apache tomcat server. Copy  indra-1.0.0-BUILD-SNAPSHOT.war file to webapp folder. Restart the tomcat. You can run the application on server and use the form hosted on
[http://localhost:8080/indra/](http://localhost:8080/indra/) to schedule job. 

#Instructions for Running Milestone 2 :

**Assumptions for this Milestone :**

     Both the applications have been already deployed on the server and can be directly used for execution.
     Copy folder from following URL https://github.com/airavata-courses/TeamIndra/tree/master/copy%20to%20server%20scratch%20dir to the directory > "/N/dc2/scratch/{Username}/" and provide permission using : chomod 777 filename 

**You will need Apache Tomcat installed to be able to run this application. You will also need to deploy war file in Tomcat. **


###Enter the following details in the config.properties file. It can be found in _/WEB-INF/classes/config.properties_ .
 
**Connection parameters**

     host.url=karst.uits.iu.edu
     host.username= {Enter your Username}
     sshkey.key_path= {Physical path to the sshkey}
     sshkey.passphrase= {Passphrase for the sshkey}

###After editing the config properties file , you can run the application on server and use the form hosted on
[http://localhost:8080/indra/](http://localhost:8080/indra/)

###Enter the details as shown below : 

![](https://www.dropbox.com/s/yb2pe2cw17xkvgy/Form.PNG?raw=1)

###Upon successful submission of the job , you will get the job ID. Record the job ID to monitor the status of the job.

![](https://www.dropbox.com/s/lsaykk5hpgjyqao/Form_2.PNG?raw=1) 


**You can use the job ID to monitor the status of the job using the Get Status section . Similarly, you can also cancel a scheduled job using the Cancel job section.**