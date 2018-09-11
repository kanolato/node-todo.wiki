# Continuous integration & delivery
The application is going to be deployed with the help of Jenkins and Helm. Our pipeline will look as follows.
1. Developer commits code.
2. Jenkins pull that code on a multibranch pipeline.
3. Jenkins runs tests.
4. If the tests were ok, Jenkins push the container built to the container registry, if not we go to step 6.
5. Jenkins would change the `values.yaml` of the chart and deploy the new version of the app.
6. Send the results of the pipeline to the team, maybe by slack or email.









