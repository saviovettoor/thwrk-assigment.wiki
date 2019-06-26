#### In here I will be discussing when our 2-tier application production setup runs on AWS.

* Our infrastructure should be always ready to scale on demand, we can achieve this using autoscaling.
* Provision infrastructure which can withstand peak loads.
* When going forward with autoscaling make sure both vertical and horizontal auto-scaling for basic metrics like CPU, RAM and Network peak.
* Implement a WAF for security, many vendors are there like AWS WAF/Akamai WAF/Barracuda WAF. this will mitigate and prevent attacks like DOS, SQL injection, cross-site scripting, etc.
* Make sure that base machines autoscaled across multiple availability zones.
* Lifecycle hooks will be placed to ensure that the AMI’s are production ready and all the services are up and running before adding to the cluster.
* Make sure that firewall is opened only to desired IP address and ports.
* Create a jump box with specific user credentials to allow access to the web, application and database servers.
* Log all the commands which are run in the jump box and other EC2 machines for audit.

#### Following is a sample cluster setup 
![alt text](https://github.com/saviovettoor/thwrk-assigment/blob/master/image/diagram-1.png "diagram-1")

### Release Management + Deployment Automation
* Use Jenkins to create jobs to build the artifact on demand.
* If you want to get the package build automatically, you can setup pre-commit hooks in the version control system. If a commit message with a particular string is detected, it can trigger the build in Jenkins.
* Once built, create an operating system specific executables like .deb or .rpm or .exe.
* Setup a repository to hold the artifacts like Yum or Debian repository.
* Push the newly built artifacts with updated version numbers to the repository and update the repository database.
* Run Puppet/CHEF agents which will check the updates to the executable against the repository.
* If any new artifact it available, it should fetch and install the artifacts.
* The document root of the web application will always be a symlink.
* Every new deployment will create a new directory and the symbolic link will be switched to the new one with reload to the web server.
* If any anomalies are detected, the symbolic link will be reverted to the last good known configuration.

![alt text](https://github.com/saviovettoor/thwrk-assigment/blob/master/image/diagram-2.png "diagram-2")

#### Handling Traffic during Peak Hours
* Apart from tuning MPM settings in the servers to handle the high load during peak hours, we can follow one of the below-mentioned recommendations.<br>
  * Provision capacity upfront, say 30 mins before the expected peak load time tear it down when the load fades away.<br>
  * Scale up and down automatically using auto-scaling on demand.<br>
  * Since only a part of the application will be accessed during the peak load, we can either export that part to S3 if it is a static asset and serve it using cloudfront.

#### Logging
* Based on the budget allocation, we can either sign up with online vendors like Sumo Logic/Datadog/Splunk for log analysis.
* If not, we can provision ELK stack in our AWS account for log analysis.
* Live logs of web, application and database server will be sent to ELK or any other tools and rendered using the rules written.
* We can visualize the logs in the dashboard provided and set alerts for necessary events.

#### Monitoring/SLA
* Basic monitoring like CPU, RAM, disk IO, disk space, load average can be achieved using open source tools like Nagios.
* If we need in-depth metrics on the process, tools like New Relic APM / Datadog APM can be signed up and can be integrated with the application so that we can get application level metrics populated.
* Alerts based on the information populated can be provisioned using tools like PagerDuty/VictorOps.
* Uptime monitoring of URL’s can also be checked using Nagios or using a paid subscription from Nodeping / Pingdom.