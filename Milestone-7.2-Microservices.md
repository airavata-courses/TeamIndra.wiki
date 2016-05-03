### What are micro-services 
Small building blocks of the system which integrate together to run a complex application. These create a logical separation between responsibilities of modules.

### Converting monolithic structure into microservices
A single project handling all the responsibilities like user management, file management, job submission and job monitoring creates monolithic structure which is difficult to scale. Hence we decided to separate the services that do not fall under concept of gateway into micro services. We identified following services as potential candidate for micro services:
1. Authentication Service
2. Database Micro-service
3. Gateway Micro-service
4. UI Micro-service
5. REST API Micro-service

Out of these till now we have completed moving first three responsibilities into separate micro services.  

### Microservice Design Implementation

* **Authentication Micro-service**: This service provides user information for the authentication purpose. As the project proceeds the user information may come from various sources like Database, Active Directory, etc hence this survice abstractly defines interface to get user details using username. 

* **Database Micro-service**: This service takes care of database operations. It defines interface for performing all current database operations. It's efficient to have a separate data service with database server on different machine than the gateway service. 

* **Gateway Micro-service**: This is the actual gateway which communicates with the supercomputer to submit the job and monitor it. 

* **Database Microservice**: This is a separate microservice intercepting calls from the other microservices, and completes the JDBC/ JPA requests by interacting with the sql server on Amazon RDS. 

### Architecture Diagram

<blockquote class="imgur-embed-pub" lang="en" data-id="AJmN7d0"><a href="//imgur.com/AJmN7d0">View post on imgur.com</a></blockquote><script async src="//s.imgur.com/min/embed.js" charset="utf-8"></script>

### Workflow 

Workflow for a single job submission is as follows:
* User visits the web page of gateway where login page is present
* User provides its username and password.
* These credentials are passed to RMI based user service which looks up this user and gives back user details including password and roles. 
* User is authenticated and given access to main UI.
* User adds job configuration and selects host server to run the job. 
* User Submits the job which goes to super computer for scheduling. The gateway service passes the job details to data service to persist the job details.

### Communication mechanism 
We have chosen java RMI as communication mechanism for these services. 

###  fault tolerance

Since its RMI based service, the load balancing and fault tolerance can be achieved efficiently. After certain connection failures to the service a new VM can be deployed where the RMI service can be hosted. The host file of gateway machine can be modified to change IP of RMI domain name to point to newly deployed VM. This way there wont be any downtime. 

Challenges faced while adding more micro-services are:
* Order of starting the services 
* Maintaining the interface consistency 


### Lessons Learned

Pros of micro-services: 
* The code gets logical separation. The responsibilities of each module looks clear.
* A service can be focused separately for further enhancement. E.g. The authentication service can now be further modified for single sign on. This was difficult when it was part of gateway code.
* Service becomes replaceable : E.g. Current database service can now be replaced with flat file based service without any affect on gateway.  

Cons of micro-services:
* The deployment part becomes complicated. If there are not enough resources the same service will consume more resources if deployed on single machine.
* The efforts for integration increases. Special efforts are required to make sure everything is working fine.
* Latency : There is chance of increase in latency on slow networks. 

### If you were to build the project again from scratch, what would you do differently?
* Micro-services from the start 
* Continuous integration from the beginning 
