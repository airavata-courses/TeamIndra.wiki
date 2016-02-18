# Welcome to the TeamIndra wiki!

## Project Milestone 1 : Application(s) that submits and monitors a job remotely on Karst

### Instructions for running the application 
**Edit the config.properties to add the following fields relating User Configuration and Job Configuration.**
**Replace the {} values with your config.**

     # connection parameters
     host.url=karst.uits.iu.edu
     host.username= {Enter your Username}
     sshkey.key_path= {Physical path to the sshkey}
     sshkey.passphrase= {Passphrase for the sshkey}

     # job configuration for scheduling the job
     job.name= {Job Name}
     job.nodes={Number of Nodes }
     job.wallTime={Walltime for the job in HH:MM:SS format}
     job.cores={Number of cores}
     job.email={Email id for job status notifications}

**After editing the config properties file , you can execute the application and choose between two sample applications we have created.**

     1. MPI Hello 
     2. Sort App

**Assumptions for this Milestone :**

     Both the applications have been already deployed on the server and can be directly used for execution.
     Copy folder from following URL https://github.com/airavata-courses/TeamIndra/tree/master/copy%20to%20server%20scratch%20dir to the directory > "/N/dc2/scratch/{Username}/" and provide permission using : chomod 777 filename 

**You can select any application.It will then automatically generate a PBS script as per the configuration , copy it to your scratch and queue the job for running and return a queue id.**
**After submitting job we have implemented polling for job status on console for all the jobs that a user has submitted. Later we can add more abstraction and optimize the job status viewing.**
** Create Application directories on server at path : 