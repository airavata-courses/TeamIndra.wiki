# Continuous Integration and Delivery
* Continuous Integration usually refers to integrating, building, and testing code within the development environment. Continuous Delivery builds on this, dealing with the final stages required for production deployment.
* Continuous Delivery just means that you are able to do frequent deployments but may choose not to do it, usually due to businesses preferring a slower rate of deployment. In order to do Continuous Deployment you must be doing Continuous Delivery.

## Evaluation of different continuous integration and delivery systems 
For this purpose , we evaluated the below two widely used systems : 
* Travis CI :
Travis CI is a distributed continuous integration service that is mainly used to build and test software projects , which can be hosted at GitHub. 

* Jenkins : 
Jenkins is an open source continuous integration tool , which is a server-based open source automation server system running in a servlet container such as Apache Tomcat.
With Jenkins, organizations can accelerate the software development process through automation. Jenkins manages and controls development lifecycle processes of all kinds, including build, document, test, package, stage, deployment, static analysis and many more.

###  Decision Making : Travis vs Jenkins  
The advantage of Jenkins is that its open source , has rich set of plugins with good documentation and a wide community support. One can hardly imagine a need that is not already covered by one or more plugins.  If one is looking for robust and flexible solution without any cost, Jenkins is the best choice.

On the other hand , Main strength of Travis is that it is simple. Unlike Jenkins that allows almost unlimited plugins, creation of innumerable jobs, complicated flows, etc, Travis is based on a single file .travis.ylm that resides in the root of your code. 
To setup Travis-CI on a github project, all you have to do is:

add a .travis.yml file at the root of your project
create an account at travis-ci.com and activate your project
The features you get are:
Travis will run your tests for every push made on your repo
Travis will run your tests on every pull request contributors will make.

Also , it has easy integration with Amazon's CodeDeploy service which would be easily be compatible with Amazon VM.

Hence , after appropriate deliberation , we decided to move ahead with Travis because of its simplicity.

## Implementation of CI/CD
The detailed workflow is described as a part of Milestone 5 : https://github.com/airavata-courses/TeamIndra/wiki/Project-Milestone-5:-Continuous-Integration-and-Deployment


## Description of files added for CI/CD system.

We used the following files for our installation process :

travis.yml : Configuration file for github 

appspec.yml : Configuration file for applications code deploy service(https://github.com/airavata-courses/TeamIndra/tree/master/Gateway%20Web%20Service)

install.sh :  Script used to install the application