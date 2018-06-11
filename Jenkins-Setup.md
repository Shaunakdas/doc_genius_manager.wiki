## Steps
### Jenkins Installation
* Setup EC2 instance to start jenkins using this [link](https://aws.amazon.com/getting-started/projects/setup-jenkins-build-server/)
* Copy the public URL `http://18.188.243.18:8080/`
### setting up Jenkins project.
* Create a new *Freestyle project*
* Add github project as your repo url
* Add repo url and credentials as your github username and password and branch name under Git section in **Source Code Management**
* Install aws-cli and docker in host ec2 instance
* Check aws installation by running `aws --version`
* Remember to add jenkins user for docker and restart jenkins
```
sudo usermod -a -G root jenkins
sudo service jenkins restart
```
* Test any command in your next build step by running in the host instance.
* Add build step as the same way you would write command in your terminal
```
DOCKER_LOGIN=`aws ecr get-login --no-include-email`
${DOCKER_LOGIN}

docker build -t admin-prod-microservice .
docker tag admin-prod-microservice:latest 536335609904.dkr.ecr.us-east-2.amazonaws.com/admin-prod-microservice:latest

docker push 536335609904.dkr.ecr.us-east-2.amazonaws.com/admin-prod-microservice:latest

aws ecs update-service --cluster microservice-prod-staging  --service admin-staging-ms --force-new-deployment
```
### Setting up github for Jenkins build trigger on every push on any branch
* Add webhook `http://18.188.243.18:8080/github-webhook/` in github repo settings *New Webhook*
### Setting up github for Jenkins build trigger on every push on specific branch
* Add webhook `http://connecpath:connecpath@18.188.243.18:8080/job/<job_url>/build` in github repo settings *New Webhook*
* Select `GitHub hook trigger for GITScm polling`