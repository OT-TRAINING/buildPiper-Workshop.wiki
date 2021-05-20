
# It's Time to start working on the Tool

<p> We have divided this lab into the different parts so that we can understand each part of the BuildPiper Tool. </p>

## Environment Creation

- In this part first we will be creating 2 Environments for our application.

First go to the Environment Section and click on `Add a Environment` button and you will be redirect to the page where we can create new environment.

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/2.png)

Now we need to choose `Dev` in the checkbox for "Environment Type" as we are creating this environment as Dev and need to fill other details as well.

```
Suggestions for Details:-
Environment Name: Dev
Select Cluster: Demo
Select Namespace: Dev
Vault Token: <Can Leave Empty>
Sonar Token: <Can Leave Empty>
```

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/3.png)

After filling all the details click on `save changes` button. and you will see that you have created new environment.

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/4.png)

Now we can click on environment name that we have created and we can see that we are getting 2 options:
1. ConfigMap
2. Secrets 

**NOTE: Follow the same steps to create `QA` Environment as well and in the end you should be having 2 environments.**

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/2.png)

Here we have completed First step of our setup and now it's time to move for next step.

## Micro-Service Setup

For this lab we are having 2-tier application where one is for `app` and one is `database`

So it means that we will be having 2 docker images those we have to build & deploy separately and make sure these are connected with each other.

As a first step, We need to go to the Services Section and click on `Create a Service` button.




