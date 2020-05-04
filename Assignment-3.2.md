## CODE
https://github.com/shivamriky/airavata-mft/tree/merge_dockerize

## **Final Problem Statement**

Address following issues/problems with Airavata-MFT:

1. **Deployment**: 
  * To deploy MFT, consul needs to be installed in the system,
  * All the services have to be build using a specific Java version,

2. **Scalability**: Currently the services are not scalable with the increase of traffic to the application.

3. **Secure Communication**: In the current version of Airavata-MFT, communication between services is not secure. 

4. **Upgrade**: It is not possible to upgrade the version of MFT easily MFT while in the deployment without zero down-time. 

5. **Observability**: Currently it is not easy to troubleshoot and maintain MFT and track the flow of requests from one service to another service. For debugging, the logs of each service have to be checked one-by-one from the command-line. 

6. **Security**: Since MFT is composed of different micro-services, and these micro-services can be deployed in different nodes within a network. This exposes our deployment to man-in-middle security attacks, since the the traffic between different micro-services is not encrypted. 

## Differences from Initial Problem Statement
Earlier we had proposed to implement our weather application using MFT, but after discussion with Professor Suresh we have decide to deploy Airavata-MFT in a service-mesh. 
One key thing that we were not able to achieve in our system is Fault-tolerance because in the beginning of the project we had to spent a considerable amount of time to dockerize all the Airavata-MFT micro-services, and deploy them in kubernetes. In addition, Jetstream cloud does not provide a load-balancer, therefore, default 'Ingress-gateway' settings of Istio do not work on it. We spent a couple of days, trying to find a way around this problem. 
Moreover, we faced some connectivity issues in MFT deployment, like when the consul service is redeployed, the agent is not able to connect to it unless it is restarted. 

## Proposed Solutions: 

* We plan to solve:
   * the deployment issues using docker, 
   * Scalability issues with Kubernetes, 
   * Security issues by encrypting the traffic between the services using mTLS,
   * allow request-tracing and improve observability using service-mesh,
   * implement strategies like blue-green deployment using a service mesh for zero down-time upgrades.


## Problem statement development : 

* https://lists.apache.org/list.html?dev@airavata.apache.org:lte=1M:akhil

* https://lists.apache.org/list.html?dev@airavata.apache.org:lte=1M:shivam


## Methodology

Our goal for this project was to containerize each microservice in MFT, deploy them using Kubernetes and explore the capabilities of Istio for security and observability. We started by investigating and understanding MFT code base to identify different services within the project and how these services interact/communicate with each other.
We identified that consul is being used for service discovery, distributed key value store and as a communication mechanism between Controller, Agent and Api service. 
Finally, we containerized the MFT micro-services in the following docker images/pods:
* API service: Used by clients for submitting/fetching requests
* Controller: Communicates with Consul for kvs, accepts live agents
* Resource service: Fetching details of the resources(files) that need to be transferred
* Secret service: Storing/Fetching the credentials for different services
* Agent: Manages the transfer of files, connections with external services
* Consul: Used for communication between different services, using a key-value pair system (something similar to Kafka).

After testing the docker containers locally we decided to deploy the application on a Jetstream server. For this task, we decided to use Kubernetes for container orchestration. 
Once the application was successfully deployed, on a Jetstream instance we started exploring the capabilities of Istio that would be useful for the project. After discussing with Professor Suresh, we decided to focus on enabling server-server authorization between MFT microservices and blue green deployment for MFT.

## Implementation : 
The following repository is the working repository of our project

* https://github.com/shivamriky/airavata-mft 
* Checkout merge_dockerize branch

Every individual in our team had different roles, and we started by containerizing the Airavata-MFT micro-services, after discussing our approach with Dimuthu and Airavata developer community. 

Next we deployed the application in kubernetes after enabling Istio side-cars. Once Istio side-cars were injected in our running pods, we worked on blue-green deployments using Istio Virtual-services, and enabling authentication between micro-services using Istio Policies. 

## Evaluations
We have evaluated our problem using Istio's different dashboards:

### [Kiali Dashboard](http://149.165.170.106:31000/)  

Username: admin, Password: admin

This dashboard can be used to check the deployment of following functionality:
1. All the MFT services are dockerized and running in Kubernetes, 
2. The **request-tracing** between the services can be viewed from the **Graph** tab of the dashboard.
3. Blue-green deployments are enabled for MFT-resource-service and MFT-secret-service using Istio **virtual-services** and **destination-rules**
4. Logs of different micro-services can now be viewed at a single place. 

### [Jaegar dashboard](http://149.165.170.106:31001)
Requests sent between different micro-services can be viewed using Jaegar. 

### [Grafana dashboard](http://149.165.170.106:31002)

All the requests between the micro-services are encrypted, and this can be verfied using the Grafana dashboard. We have enforced this explicitly using Istio **authentication policy**.
[Use the following link](http://149.165.170.106:31002/d/UbsSZTDik/istio-workload-dashboard?orgId=1&refresh=10s&var-namespace=default&var-workload=consul-deployment&var-srcns=All&var-srcwl=All&var-dstsvc=All)  - > "Bytes sent to incoming TCP connection graph" shows that all the incoming traffic is mTLS secure



## Conclusions and Outcomes: 

What did you conclude based on your evaluations? How do you objectively substantiate your conclusions?  Negative conclusions are acceptable if properly substantiated.

We would like to conclude that Service-Mesh technologies are definitely very helpful in a complex micro-service architecture. Even without touching a single line of code in Airavata-MFT, we were able to secure the communication between all the micro-services using mTLS, provide UIs and reports for debugging micro-services, provide easy access to logs and enable request-tracing, enable Prometheus and grafana for workload information, and enable blue-green deployments for some of the micro-services. 
Service-mesh is the way to go for future and we see them playing  an important role in the micro-service architecture. 

## Team Member Contributions:

Akhil:
* Execution flow study of MFT
* Analyzed and Executed  Multiple ways of running MFT and building Docker Images with respect to MFT execution flow ,Communication of services and Tested them 
* Finalized a better way of Building Container images and Containerized Services with docker and resolved issues 

https://github.com/shivamriky/airavata-mft/blob/1bd9876804dcebfea20b9b6cbf0e1353de6051c9/controller/Dockerfile
https://github.com/shivamriky/airavata-mft/commit/1bd9876804dcebfea20b9b6cbf0e1353de6051c9
https://github.com/shivamriky/airavata-mft/blob/merge_dockerize/api/service/Dockerfile
https://github.com/shivamriky/airavata-mft/blob/merge_dockerize/services/secret-service/server/Dockerfile
https://github.com/shivamriky/airavata-mft/commit/5bf802c833ceefa4398dc6561bca97e5905e8a7c
https://github.com/shivamriky/airavata-mft/commit/2fcf1d96c2aec658fc6bdfdeb6bd86b2a1e1dd19

 

Aarushi:
* Setting up docker environment and resolving the networking issues related to service-service communication. 
* Deployment of services and pods using Kubernetes on Jetstream.
* Enabling blue green deployment of the services and traffic routing.

Commits:
https://github.com/shivamriky/airavata-mft/commit/9811384a9b6d1f41ac1b67bf712d104b8d0d3c5
https://github.com/shivamriky/airavata-mft/commit/7023ea378b90eaad5a487ae03e839816a8e9d5da
https://github.com/shivamriky/airavata-mft/commit/7c87f4eaf85586915d39b7257fd42656bb3a3dad
https://github.com/shivamriky/airavata-mft/commit/64f0681fe75d2e6f4c1a6c60fe24842514c59298

Shivam: 
* Setting up of Kubernetes environment and setting up Istio with Kiali, Grafana in the kubernetes cluster
* Enforcing mTLS authorization policies, and dockerizing consul service.
* Debugging and testing MFT services for blue-green deployment

Commits:
https://github.com/shivamriky/airavata-mft/commit/02143d20288291878d6d3be2b8293bf5b1e55ed8
https://github.com/shivamriky/airavata-mft/commit/64daf1fc50d5a22f2cea69190daca085b97c1da7
https://github.com/shivamriky/airavata-mft/commit/9d7feabc868f19789f3f714ba6480787a81aa12a
https://github.com/shivamriky/airavata-mft/commit/b5daacc78ba7138884a09deebbdce99862e95162