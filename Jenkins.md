Jenkins
https://jenkins.io/

Download
LTS Release

Configuration
jenkins.war

Start Jenkins before installing it. 
	by running "java -jar jenkins.war".

	
Going to the following URL http://<hostname>:8080/

"Install as Windows Service" 

Create a Master (Fitnesse) and many Slave Node (Fitnesse Aget)

Slave: 
https://wiki.jenkins-ci.org/display/JENKINS/Launch+Java+Web+Start+slave+agent+via+Windows+Scheduler

If config slave agent error with :  java -jar slave.jar -jnlpUrl http://<JenkinsHostName>:8080/computer/<nodeName>/slave-agent.jnlp

Then 

**Copy slave-agent.jnlp to plugin folder**

$ java -jar slave.jar slave-agent.jnlp

Install Fitnesse to GIT

And Jenkins get Fitnesse from GIT and deploy to slave agent

FitNesse.Jenkins

FreeStyleProject
Target Page: FrontPage.SuitVerifyOrder

 	
Path to fitnesse xml results file: FrontPage.SuitVerifyOrder.xml


Post-build Actions: **/*.xml