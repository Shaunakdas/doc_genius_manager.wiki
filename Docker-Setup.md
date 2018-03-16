## Questions regarding ecs.
* Why is ALB needed?
* Updating Docker image on Amazon ECR. Restart Task and Service after image update.
* Adding instances using AWS GUI in service
* Adding instances using traffic load
* Sidekiq setup using Elasti Cache
## Docker commands
* Check whether docker is installed
```
docker --version
```
### Related to Dockerhub
* Login to docker hub.
```
docker login
```
* Build Docker image
```
docker run -p 3000:3000 shaunakdas2020/latest
```
> Using username and image name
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
### Links used to build this
* [Dockerfile](https://www.engineyard.com/blog/using-docker-for-rails) reference for Rails
* [docker-compose](https://nickjanetakis.com/blog/dockerize-a-rails-5-postgres-redis-sidekiq-action-cable-app-with-docker-compose) reference for rails