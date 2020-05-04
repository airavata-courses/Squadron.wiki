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




