Demo Project: CD - Deploy Application Automatically with Docker from Jenkins Pipeline to EC2 Instance

Technologies used:
	- AWS, Jenkins, Docker, Linux, Git, Java, Maven, Docker Hub

Project Description:
	- Prepare AWS EC2 Instance for deployment (Install Docker)
	- Create ssh key credentials for EC2 server on Jenkins
	- Extend the previous CI pipeline with deploy step to ssh into the remote EC2 instance and deploy newly built image from Jenkins server
	- Configure security


- Connect to EC2 server instance from Jenkins server via ssh (ssh agent)
	- Manage Jenkins > Plugins > Available plugins > Search ssh agent
		- install
	- Create credentials for EC2
		- kind : SSH username with private key
		- id : ec2-server-key
		- user : ec2-user
		- password: cat .ssh/docker-server.pem
	- Use SSH agent in jenkins file
		- go to multi-branch pipeline
			- pipeline syntax
				- Sample Step : sshagent : SSH Agent
				- select ec2-user
				- Generate Pipeline Script
				```bash
				sshagent(['ec2-server-key']) {
				}
				```
	- Edit jenkinsfile
		```bash
		stage("deploy") {
			steps {
				script {
					sshagent(['ec2-server-key']) {
						def dockerCmd = 'docker run -p 3080:3080 -d olordabidewithme/demo-app:1.0'
						sh "ssh -o StrictHostKeyChecking=no ec2-user@ip ${dockerCmd}"
					}
				}
			}
		}
		```
	- Configure firewall
		- allow jenkins connect
			- inbound rules
				- rule 1 :
					- type : SSH
					- port : 22
					- IP : ip of jenkins server
				- rule 2:
					- type : Custom TCP
					- port : 3080
	- Run jenkins pipeline and access Webapp
		- http://ec2_ip:3080
 
- Execute docker run on EC2 instance


Notes
	- Deploying App using SSH
		- Applicable for all servers or cloud providers
	- Simple Use Case
		- for smaller projects
		- connect to server and start 1 docker container
	- Complex Setups
		- deployments : tens or hundreds of containers
		- container orchestration tool [kubernets]
	- Deploying using docker compose
