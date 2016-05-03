#Project Milestone-5
#Instructions for code compilation 
1. Checkout code from milestone 5 branch from https://github.com/airavata-courses/TeamIndra/tree/master/Gateway%20Web%20Service  
Installation instructions are same as the previous : https://github.com/airavata-courses/TeamIndra/wiki/Project-Milestone-4

1. We first configured and linked Travis CI to the repository.

2. For Travis CI create a .travis.yml file in the root of your repository with the necessary instructions for project deployment. This file is required for every branch if Travis CI needs to be triggered.

3. Also configure the necessary settings on https://travis-ci.org/profile/

 4. Try testing the configuration by pushing a change to the branch that you want to deploy.

5. You can find the entire build log on https://travis-ci.org/airavata-courses/TeamIndra/branches

6. Create a new profile in Amazon in IAM for Travis and assign the necessary permissions using Policies Tab.Also create roles for CodeDeploy using the AWSCodeDeploy Role.

7. Create an Amazon S3 bucket where the application to be deployed can be pushed as a zip.

8. Create a CodeDeployApplication using the above create CodeDeployRole. Create and Amazon EC2 instance and launch it.

9. Connect to the VM instance using ssh and install and start the CodeDeploy service. Also install the necessary software and services required for deploying the application. ( eg : Apache Tomcat , MySQL server ).

10. Now create an appspec.yml file in your repository. An AppSpec file must be named appspec.yml. It must be placed in the root of an application's source code's directory structure. AppSpec files that do not follow this requirement will cause associated deployments to fail.  
After you have a completed AppSpec file, you bundle it, along with your deployable content, into an archive file (zip, tar, or compressed tar). For more information regarding the appspec file refer : http://docs.aws.amazon.com/codedeploy/latest/userguide/app-spec-ref.html

11. Also if you want to deploy your code using special instructions and directory settings , you can write your own shell script and execute it using the appspec file.**

For testing the process , you can push a commit to the GitHub branch and Travis will automatically build and push the application to the Amazon S3 bucket . The code will then be deployed using the appspec file. 

`Project Specific Deployment instructions :   `   
`1. Modify the .travis.yml file and change : `
   `a) region and bucketname depending on your configuration.`
   `b) the application name.`

`2. Configure your Travis CI and add variables $AWS_ACCESS_KEY and $AWS_SECRET_KEY so that it picks up variables from there.`

`3. Connect to your VM instance using ssh client and install Maven, Tomcat and MySQL server .`

`4. Also ensure port 8080 is allowed and opened.`

`5. Modify the install.sh script and the appspec.yml as required.`

`6. Change the root-context.xml file and put the login credentials for the MySQL Server database before deploying.`
