# Welcome to the Squadron wiki!

## Assignment 3

### Problem statement
How secure are Service Mesh technologies? Can they stop things like Byzantine failures?  

### Proposed solution
We will implement Istio service mesh and explore its capabilities in our application as our application has many aspects of security and  it is not very secure. 

### Implementation plan
We will try to address the following security challenges. 
1. The communication between micro-services is not secure,
2. the api calls to the micro-services is not secure. 
3. In addition, our application is deployed on http instead of https. 

### Communication links



### Stretch goals
These are some other things that we would be interested to explore, if we are left with more time. 
### Load balancing
In our current implementation we are using L4 Round Robin Load Balancing using kube-proxy. Any request to our backend pods is routed to kube-proxy which forwards it to one of the available pod in a round robin fashion. This is the default in the kubernetes cluster. In this assignment we plan to use the load balancing capability offered by a service mesh technology to route traffic across the network based on latency and variable load on the backend pods.

### Fault Tolerance
In this assignment we aim to make our application more resilient by using service mesh features such as retries and timeouts, circuit breakers, health checks and outlier Detection. 


### Security 

Currently in our application , any service can communicate with any other service ,There needs to be a security strategy on who can community with whom among the services. 

There is no end to end encryption for communication between services . The Communication can be automatically encrypted with mTLS using service mesh features for issuing and managing the certificates. 

### Observability
Use a service mesh to to troubleshoot, maintain, and optimize our application. As the current method of debugging is quite slow and ineffective. We have to go into all the pods and check their logs, and if we imaging many replicas it will become hard to figure out which pod should be checked. [Istio example](https://istio.io/docs/concepts/observability/)

## Assignment 2

Following tasks have been accomplished as part of Assignment 2:
 
* Unit test cases for the microservices
* Containerization of all microservices
* Setting up Jetstream infrastructure using Terraform
* Setting up of Kubernetes cluster on Jetstream VMs using Ansible scripts
* Setting up CI/CD pipeline using Jenkins (http://149.165.171.122:32323/job/Squadron/job/develop/) Username: admin Password: admin
* Setting up of persistent storage for user management and session management services using kubernetes persistent volume and persistent volume claims. 
* Load testing using Jmeter

### Kubernetes clusters

We have 1 master node and 3 worker nodes.

* **Master** 149.165.171.122     user=ubuntu
* **Worker1** 149.165.171.136    user=ubuntu
* **Worker2** 149.165.171.121    user=ubuntu
* **Worker3** 149.165.169.55     user=ubuntu

### Notes for the evaluator
* We have two services that use persistent storage and these services are running Worker3. Please don't kill worker 3 as without persistent storage these services will not be able to run. 
* We are using helm charts for installing our kubernetes application. The pod that is run by Jenkins uses a kubernetes service account to install or upgrade our services in the cluster. 

## Assignment 1
We are building a application where we are giving a user the cost he can save by harvesting the rain water fallen over his roof . 

We are calculating the rain fall over his roof by considering the amount of rainfall in the area of user house by conidering Zip Code . 

More details about the calculations are present in the below issue 

https://github.com/airavata-courses/Squadron/issues/4

we are displaying all the  results for  all the user inputs. 

The Micro-services are implemented as per the architecture mentioned below .

![Architecture ](https://user-images.githubusercontent.com/5948157/74495966-45a09400-4eff-11ea-8556-52300ba422cb.png)