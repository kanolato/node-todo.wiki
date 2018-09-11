# Cluster addons
Our cluster needs the essentials. We are going to deploy `metrics-server` to extract metrics of the basic resources of the cluster, and `nginx-ingress-controller` to manage the extern access to the services in our cluster (in a basic way too). We also need a package manager that will help providing an easy way to configure the different application relases, in this case is `Helm`.

## Metrics-server
Metrics-server has the duty of expose Kubernetes metrics, from our pods and nodes.
### Deploy
To deploy `metrics-server` execute:
```
kubectl apply -f https://raw.githubusercontent.com/kubernetes/kops/master/addons/metrics-server/v1.8.x.yaml
```
#### Validating
To see if metrics-server was deployed correctly, we need to see if it has started to retrieve metrics. 
We execute the following:
```
kubectl top nodes
```
A successful deploy would give the next output:
```
NAME                                          CPU(cores)   CPU%      MEMORY(bytes)   MEMORY%
ip-172-20-33-158.us-west-2.compute.internal   31m          1%        991Mi           25%
ip-172-20-48-72.us-west-2.compute.internal    40m          2%        1043Mi          27%
```
If the output is as the following, we have to wait a few more minutes and then ask for metrics again.
```
error: metrics not available yet
```
### Delete
Just execute:
```
kubectl apply -f https://raw.githubusercontent.com/kubernetes/kops/master/addons/metrics-server/v1.8.x.yaml
```
## Nginx Ingress Controller
Our ingress controller implementation of choice would be Nginx, it is going to provide basic load balancing, SSL termination and name-based virtual hosting.

### Deploy 
As we are on AWS we have some choices available to loadbalance our traffic, we can put a ALB, ELB or a NLB, in this case our ingress controller only supports the last two, so we are going to deploy an ELB in L4 layer cause I dont own a domain to put certificates to.
```
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/master/deploy/mandatory.yaml
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/master/deploy/provider/aws/service-l4.yaml
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/master/deploy/provider/aws/patch-configmap-l4.yaml

```
#### Validating
To see if everything was deployed successfully we can check if our service with type loadBalancing has a external-ip.
```
kubectl get svc -n ingress-nginx
```
If everything was ok, we will get the following:
```
NAME                   TYPE           CLUSTER-IP      EXTERNAL-IP                                                              PORT(S)        AGE
default-http-backend   ClusterIP      100.70.131.37   <none>                                                                   80/TCP         56m
ingress-nginx          LoadBalancer   100.64.41.33    a789c2a96b32711e8913d0afce5b0b54-885123796.us-west-2.elb.amazonaws.com   80:31373/TCP   56m
```
Now that we have the alias of our ELB, we could configure the Route 53 DNS with a type A register.

### Delete
To delete the ELB and the ingress-controller implementation we just have to execute:
```
kubectl delete -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/master/deploy/mandatory.yaml
kubectl delete -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/master/deploy/provider/aws/service-l4.yaml
kubectl delete -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/master/deploy/provider/aws/patch-configmap-l4.yaml
```

## Helm
### Install helm on local machine
https://docs.helm.sh/using_helm/#install-helm
### Deploy tiller
1. Create service account for tiller
```
kubectl apply -f https://gist.githubusercontent.com/kanolato/ae9f1188745c1a1edd669570acc58ad3/raw/7f945de93b3018bdc621748d6217d41c03b66ec5/helm-service-account.yaml
```
2. Initialize tiller
```
helm init --service-account tiller
```
### Delete tiller
```
kubectl delete deployment -n kube-system tiller-deploy
kubectl delete -f https://gist.githubusercontent.com/kanolato/ae9f1188745c1a1edd669570acc58ad3/raw/7f945de93b3018bdc621748d6217d41c03b66ec5/helm-service-account.yaml
```



