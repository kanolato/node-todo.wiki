# Kubernetes cluster
## Prerequisites
* [Kops](https://github.com/kubernetes/kops#installing)
* [Kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/#install-kubectl)
* [AWS Command Line Interface](https://docs.aws.amazon.com/cli/latest/userguide/installing.html)
* One fat cup of coffee & a dope playlist
## Prepare local environment
```
# Optional. Profile of the AWS Access keys
export AWS_PROFILE=kanolato

# Name of the cluster
export NAME=kanolato.k8s.local

# S3 bucket with our clusters states
export KOPS_STATE_STORE=s3://kanolato-k8s-clusters

# AWS Access keys
export AWS_ACCESS_KEY_ID=$(aws configure get aws_access_key_id)
export AWS_SECRET_ACCESS_KEY=$(aws configure get aws_secret_access_key)

# Kubernetes version
export KUBERNETES_VERSION=1.10.7

# Number of worker and master nodes
 export WORKER_COUNT=1
 export MASTER_COUNT=1

# Deployment zones of the nodes
export WORKER_ZONES=us-west-2a
export MASTER_ZONES=us-west-2c

# Instance size of the nodes
export WORKER_SIZE=t2.small
export MASTER_SIZE=t2.medium

# Flag to override some configuration. In this case ETCD version due recent bugs https://t.co/DHJhl3YY4o
export KOPS_FEATURE_FLAGS=SpecOverrideFlag

# AWS region
export REGION=us-west-2 

# Image that will be installed in the nodes, in this case CoreOS(Debian by default)
export IMAGE=$(aws ec2 describe-images --region=$REGION --owner=595879546273 \
 --filters "Name=virtualization-type,Values=hvm" "Name=name,Values=CoreOS-stable*" \
 --query 'sort_by(Images,&CreationDate)[-1].{id:ImageLocation}' --output text)

 # Network overlay https://cilium.io/
 export OVERLAY=cillium
```

## Create cluster definition
We create the cluster definition by executing:
```
kops create cluster \
    --kubernetes-version ${KUBERNETES_VERSION} \
    --networking cillium \
    --zones ${WORKER_ZONES} \
    --node-count ${WORKER_COUNT} \
    --node-size ${WORKER_SIZE} \
    --master-zones ${MASTER_ZONES} \
    --master-count ${MASTER_COUNT} \
    --master-size ${MASTER_SIZE}  \
    --image ${IMAGE} \
    --override "cluster.spec.etcdClusters[*].version=3.1.11" \
    --cloud-labels "Team=Wakanda,Owner=Shuri" \
    ${NAME}
```
> Not a single AWS resource will be provisioned yet. We are just creating the cluster definition.

## Customize Cluster
Because we may be deploying [Istio](https://istio.io/) later on, and also we need autoscaling of our services. In order to have those features we have to edit our cluster definition.
```
kops edit cluster ${NAME}
```
Then at the end of our editor we put this (just copy and paste it has proper indentation):
```
  kubeAPIServer:
    admissionControl:
    - NamespaceLifecycle
    - LimitRanger
    - ServiceAccount
    - PersistentVolumeLabel
    - DefaultStorageClass
    - DefaultTolerationSeconds
    - MutatingAdmissionWebhook
    - ValidatingAdmissionWebhook
    - ResourceQuota
    - NodeRestriction
    - Priority
    runtimeConfig:
      autoscaling/v2beta1: "true"
```
Then we update the cluster definition in our bucket.
```
$ kops update cluster $NAME
```
## Build the cluster
This step takes some time, so its time to make use of that cup of coffee and hopefully our playlist has a long way to go.

Be careful with this command this is actually going to provision all of the AWS resources needed by our cluster definition.
```
kops update cluster ${NAME} --yes
```

## Validating the cluster
We need to know when our cluster is ready, we do that by executing:
```
kops validate cluster
```
When the command above drops at the end something like this:
```
Your cluster kanolato.k8s.local is ready
```
Means that the cluster is ready.
### Using the cluster
At the time the `kops update cluster ${NAME} --yes` has proper ended its execution the `~/.kube/config` its already configured to talk to the cluster with `kubectl`. 

We can execute `kubectl get nodes` to check the connection with our cluster. 

If we need the `kubeconfig` file, we can execute:
```
kops export kubecfg --name ${NAME} fileName
```

## Delete the cluster 😢
If we need to say goodbye to our cluster. First wee need to check if there is no resources used and not declared in our cluster definition, this resources could be some EBS volumes, ELB, ALB... etc, everything that was not provisioned with KOPS and has to be erased. Why? because kops its only going to delete the resources saved in the cluster definition of our bucket.

To delete the cluster:
```
kops delete cluster ${NAME}  --yes
```





















