## Evaluations
We have evaluated our problem using Istio's different dashboards:

### [Kiali Dashboard](http://149.165.170.106:31000/)  

Username: admin, Password: admin

This dashboard can be used to check the deployment of following functionality:
1. All the MFT services are dockerized and running in Kubernetes, 
2. The request-tracing between the services can be viewed from the **Graph** tab of the dashboard.
3. Blue-green deployments are enabled for MFT-resource-service and MFT-secret-service using Istio virtual-services. 
4. Logs of different micro-services can now be viewed at a single place. 

### [Jaegar dashboard](http://149.165.170.106:31001)
Requests sent between different micro-services can be viewed using Jaegar. 

### [Grafana dashboard](http://149.165.170.106:31002)
All the requests between the micro-services are encrypted, and this can be verfied using the Grafana dashboard. 
[Use the following link](http://149.165.170.106:31002/d/UbsSZTDik/istio-workload-dashboard?orgId=1&refresh=10s&var-namespace=default&var-workload=consul-deployment&var-srcns=All&var-srcwl=All&var-dstsvc=All)  - > "Bytes sent to incoming TCP connection graph" shows that all the incoming traffic is mTLS secure