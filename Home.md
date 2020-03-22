# Welcome to the Squadron wiki!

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