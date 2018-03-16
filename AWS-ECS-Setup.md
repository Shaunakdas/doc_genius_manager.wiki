### Why ALB?
* Amazon ECS helps in getting up multiple ec2 instances as well as multiple containers. Each time a new container or instance is created(using a separate task) under same service, a new ec2 instance is created and hence new IP is provided. So, ALB helps in equally assign all requests and maintain same IP( actually CNAME).
## Terminologies
### Load Balancing
#### Application Load Balancer
* Internet facing service which can route requests coming for multiple different services to each one of them based on its Url. Lets say mobile wants to access `mobile.url.com` and web wants to access `web.url.com`. Now both of these urls can be setup to forward CNAME to DNS of ALB and then based on these urls, ALB will decide which service to forward to.
#### ALB Listener
* For Internet facing ALB, there can be 2 options for Listeners - HTTP(80) and HTTPS(443). While adding listener, default target group is needed (which will be used if no rule matches provided rules)
#### ALB Listener Rule
* To configure host-based routing, choose Host and type the hostname (for example, \*.example.com). To configure path-based routing, choose Path and type the path pattern (for example, /img/\*). For Forward to, choose a target group.
#### Target Groups
* Each target group is used to route requests to one or more registered targets. We can route request to any target group to Instance or IP.
### Elastic Container Service(ECS)
![ECS Helper Diagram](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/images/overview-fargate.png)
#### Cost: 
* Under this service, you only pay for EC2 instances used.
#### Repository
* Using `Dockerfile` images can be pushed to ECS repositories
#### Task Definition
* The task definition is a text file, in JSON format, that describes one or more containers, up to a maximum of ten, that form your application. It can be thought of as a blueprint for your application. 
#### Cluster
* **Using ECS cli** `ecs-cli` can be used to create a cluster and start services and tasks in that cluster with just 1 command with `docker-compose.yml` file.
* **Using GUI** A cluster can be created by specifying Security Group, VPC and Keypair. 
* Every cluster has 1 or more EC2 instances which are fixed/provided at the creation of cluster.  ECSInstance can be seen in EC2 list. 
> Never delete ECS Instance by hand, then that cluster becomes useless. Only delete ECS Instance from Cluster.
#### Task
* A task is the instantiation of a task definition within a cluster. After you have created a task definition for your application within Amazon ECS, you can specify the number of tasks that will run on your cluster.
#### Service
* Used to define Task in 1 cluster.