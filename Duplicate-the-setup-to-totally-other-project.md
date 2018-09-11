# Duplicate the setup to totally other project
To reuse some of the code and configuration, we need to copy the jenkinsfile and edit it to match the test, and label of our container. Also we need to create a Helm chart to help us achieve the multi-branch deployment. 

The workflow would be the same since our jenkins project would be a multibranch pipeline.
1. Pull the code
2. Run tests
3. Build and push the container image.
4. Deploy on Kubernetes
5. Retrieve and expose results.