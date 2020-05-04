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



## Implementation : 
The following repository is the working repository of our project

* https://github.com/shivamriky/airavata-mft 


## Conclusions and Outcomes: 

What did you conclude based on your evaluations? How do you objectively substantiate your conclusions?  Negative conclusions are acceptable if properly substantiated.

We would like to conclude that Service-Mesh technologies are definitely very helpful in a complex micro-service architecture. Even without touching a single line of code in Airavata-MFT, we were able to secure the communication between all the micro-services using mTLS, provide UIs and reports for debugging micro-services, provide easy access to logs and enable request-tracing, enable Prometheus and grafana for workload information, and enable blue-green deployments for some of the micro-services. 
Service-mesh is the way to go for future and we see them playing  an important role in the micro-service architecture. 
