## Steps
### Jenkins Installation
* Setup EC2 instance to start jenkins using this [link](https://aws.amazon.com/getting-started/projects/setup-jenkins-build-server/)
* Copy the public URL `http://18.188.243.18:8080/`
### setting up Jenkins project.
* Create a new *Freestyle project*
### Setting up github for Jenkins build trigger on every push on any branch
* Add webhook `http://18.188.243.18:8080/github-webhook/` in github repo settings *New Webhook*
* Add github project as your repo url
* Add repo url and credentials as your username and password under Git section in **Source Code Management**