## Questions regarding ecs.
* Why is ALB needed?
> Each time a new container or instance is created(using a separate task) under same service, a new ec2 instance is created and hence new IP is provided. So, ALB helps in equally assign all requests and maintain same IP( actually CNAME).
* Updating Docker image on Amazon ECR. Restart Task and Service after image update.
* Adding instances using AWS GUI in service
* Adding instances using traffic load
* Sidekiq setup using Elasti Cache
## Docker commands
* Check whether docker is installed
```
docker --version
```
* Check how many container instances are active
```
docker ps
```
* Run command inside docker container
```
docker exec -it <Container_id>  /bin/bash
```
* Check Rails logs
```
tail -n 100 -F log/production.log
```

### Related to Dockerhub
* Login to docker hub.
```
docker login
```
* Build Docker image
```
docker build -t friendlyhello .
```
* Run Docker Image
```
docker run -p 3000:3000 friendlyhello
```

### Related to AWS EC2 Container System
* Get Login command
```
$(aws2 ecr get-login --no-include-email --region ap-south-1)
```
* Login to docker hub using terminal output in last step
* Build Docker image
```
docker build -t connecpath-admin .
```
* Tag Docker Image
```
docker tag connecpath-admin:latest 536335609904.dkr.ecr.us-east-2.amazonaws.com/connecpath-admin:latest
```
* Push Docker Image to AWS ECR
```
docker push 536335609904.dkr.ecr.us-east-2.amazonaws.com/connecpath-admin:latest
```
## Files to be added for docker initialization
* Dockerfile
```
FROM ruby:2.3

RUN mkdir -p /usr/src/app
WORKDIR /usr/src/app

RUN apt-get update && apt-get install -y nodejs mysql-client postgresql-client sqlite3 vim --no-install-recommends && rm -rf /var/lib/apt/lists/*

ENV RAILS_ENV production
ENV RAILS_SERVE_STATIC_FILES true
ENV RAILS_LOG_TO_STDOUT true

COPY Gemfile /usr/src/app/
COPY Gemfile.lock /usr/src/app/
RUN bundle config --global frozen 1
RUN bundle install --without development test

COPY . /usr/src/app

EXPOSE 3000
CMD ["rails", "server", "-b", "0.0.0.0"]
``` 
> Add environment variables, update ruby version to 2.4 if your ruby version is that.
* .dockerignore
```
.git
.dockerignore
.byebug_history
log/*
tmp/*
```
* docker-compose.yml : once an image is pushed to AWS ECR using above commands. Use the url to finish the compose file here. 
```
version: '2'

services:
  web:
    build: .
    command: bundle exec puma -C config/puma.rb
    image: '536335609904.dkr.ecr.us-east-2.amazonaws.com/connecpath-admin' 
    ports:
      - 80:3000
    environment:
      - chatbot_host=http://chatconnecpath.tk/
      - notification_host=http://notificationconnecpath.tk/
      - manager_host=http://managerconnecpath.tk/
      - SECRET_KEY_BASE=0ff4c99a2dede340ee89a19296d6daf731e5624e8c1566c00e8242a59ef6ce20588a762f037da53620aaac50a15e8c24ad7f5edcc273f02035b365af54224c71
      - ELASTICSEARCH_URL=https://search-connecpath-local-rjb5cihhxyqjuyvqbw7kbm6o3q.us-east-2.es.amazonaws.com
      - RAILS_ENV=production
  sidekiq:
    image: '536335609904.dkr.ecr.us-east-2.amazonaws.com/connecpath-admin'
    command: bundle exec sidekiq -C /usr/src/app/config/sidekiq.yml
```
### Setting up multiple services within one container
* First configure the cluster to be used with ecs-cli
```
ecs-cli configure  --region us-east-2 --cluster admin-trial
```
* Set the VPCs, security groups and subnets using this command. use t2.small to have enough memory to atleast change the container
```
ecs-cli up --keypair discourse_retrial --capability-iam --size 1 --instance-type t2.small --vpc vpc-69aafc00 --security-group sg-4402dd2c --subnets subnet-dfcaaaa4   --force
```
* To start the task directly
```
ecs-cli compose up
```
### Links used to build this
* [Dockerfile](https://www.engineyard.com/blog/using-docker-for-rails) reference for Rails
* [docker-compose](https://nickjanetakis.com/blog/dockerize-a-rails-5-postgres-redis-sidekiq-action-cable-app-with-docker-compose) reference for rails
* [docker-compose using ECS cli](https://medium.com/@Electricste/amazon-ecs-using-the-cli-with-docker-compose-74287f19b181) using docker-compose to setup ECR
* [ELK Setup using docker-compose](ericlondon.com/2017/01/26/integrate-rails-logs-with-elasticsearch-logstash-kibana-in-docker-compose.html) ElasticSearch, Lograge and Kibana setup to see through logs.
