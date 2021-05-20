# BuildPiper Workshop

## Before you begin

### Prerequisites

- Give admin your Email Address and ask for account creation.
- After admin's confirmation make sure you are receiving email having your password details on email address provided by you.
- Make sure you are able to login into the BuildPiper Console and the Home page will look like below:

![](https://github.com/OT-TRAINING/buildPiper-Workshop)


# It's Time to start working on the Tool

<p> We have divided this lab into the different parts so that we can understand each part of the BuildPiper Tool. </p>

## Environment Creation

- In this part first we will be creating 2 Environments for our application.

First go to the Environment Section and click on `Add a Environment` button and you will be redirect to the page where we can create new environment.

![](https://github.com/OT-TRAINING/buildPiper-Workshop)

Now we need to choose `Dev` in the checkbox as we are creating this environment as Dev and need to fill other details as well.

![](https://github.com/OT-TRAINING/buildPiper-Workshop)

After filling all the details click on `save changes` button. and you will see that you have created new environment.

![](https://github.com/OT-TRAINING/buildPiper-Workshop)

**NOTE: Follow the same steps to create `QA` Environment as well and in the end you should be having 2 environments.**

![](https://github.com/OT-TRAINING/buildPiper-Workshop)

Here we have completed First step of our setup and now it's time to move for next step.

## Micro-Service Setup

For this lab we are having 2-tier application where one is for `app` and one is `database`

So it means that we will be having 2 docker images those we have to build & deploy separately and make sure these are connected with each other.

As a first step, We need to go to the Services Section and click on `Create a Service` button.




