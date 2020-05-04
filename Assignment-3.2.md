## **Final Problem Statement**

Address following issues with Airavata-MFT:

1. **Deployment**: 

* Problems:- 
  * To deploy MFT consul needs to be installed in the system,


The services are not easily deployable in all the systems due to the use of different versions of dependencies in different systems.

2. **Scalability**: Currently the services are not scalable with the increase of traffic to the application 

3. **Secure Communication**: In the current version of Airavata-MFT, communication between services is not secure. 

4. **Upgrade**: It is not possible to upgrade the version of MFT easily MFT while in the deployment 

5. **Observability**: Currently it is not easy to troubleshoot and maintain MFT and track the flow of requests from one service to another service 

## Proposed Solutions: 

* We plan to solve the deployment issues using docker, Scalability issues with Kubernetes, and Implement strategies like blue-green deployment using a service mesh platform like Istio. 

* We plan to use envoy proxy for securing the communication between services 

## Problem statement development : 

* https://lists.apache.org/list.html?dev@airavata.apache.org:lte=1M:akhil

* https://lists.apache.org/list.html?dev@airavata.apache.org:lte=1M:shivam



## Implementation : 
The following repository is the working repository of our project

* https://github.com/shivamriky/airavata-mft 




