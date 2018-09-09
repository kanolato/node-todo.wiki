# Kubernetes cluster

## Prepare local enviroment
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

# Nodes deployment zones
export WORKER_ZONES=us-west-2a
export MASTER_ZONES=us-west-2c

# Flag to override some configuration. In this case ETCD version due recent bugs https://t.co/DHJhl3YY4o
export KOPS_FEATURE_FLAGS=SpecOverrideFlag

# AWS region
export REGION=us-west-2 

# Image that will be installed in the nodes, in this case CoreOS(Debian by default)
export IMAGE=$(aws ec2 describe-images --region=$REGION --owner=595879546273 \
 --filters "Name=virtualization-type,Values=hvm" "Name=name,Values=CoreOS-stable*" \
 --query 'sort_by(Images,&CreationDate)[-1].{id:ImageLocation}' --output text)
```

## Create cluster definition

