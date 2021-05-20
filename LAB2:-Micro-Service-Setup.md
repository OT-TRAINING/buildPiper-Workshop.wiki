
## Micro-Service Setup

For this lab we are having 2-tier application where one is for `app` and one is `database`.

[Repo Link](https://github.com/OT-TRAINING/buildPiper-Workshop.git)

So it means that we will be having 2 docker images those we have to build & deploy separately and make sure these are connected with each other.

As a first step, We need to go to the Services Section and click on `Create a Service` button.

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/10.png)

Choose the Service Name that you want to have and click on `Save & Continue`.

```
Name of Your Service: {YOUR-TEAM-NAME}-dev
```

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/11.png)

Now Select `Environment` and `User Group Access` that you want to give to the service and click on `Save & Continue`.

```
Environment: dev
User Role Group: DEV
```

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/12.png)

Now you are at Service Home Page where you can choose all the steps you want to perform on this service.

It's time when we can start working with `Configure CI` part.

Click on `Configure CI` button that is placed on center.

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/13.png)

Fill the required details for `Source Details` section and click on `Continue`.

```
GIT URL: https://github.com/OT-TRAINING/buildPiper-Workshop.git
Repo Credentials: <NOT REQUIRED>
Click on LOAD BRANCHES and choose the "MAIN" branch.
Dockerfile Path: ./Dockerfile.mysql
Image Name: {YOUR-TEAM-NAME}-dev/dev/dev   # This name will come automatically 
```

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/14.png)

Fill the required details for `CI Details` section and click on `Continue`.

```
Language: Other       #As this service is for MySQL DB
CI Scope: NO
```

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/15.png)

Fill the required details for `Env Variable` section and click on `Continue`.

```
We are leaving it default for now by setting it to no
```

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/16.png)

Fill the required details for `Hooks` section and click on `Submit`.

```
We are leaving it default for now by setting it to no
```

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/17.png)

Now your job is ready for building the Image.

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/18.png)

Now Click on `Build` and After that again on `Build` to run the build job for Database service.

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/19.png)

Click on `HISTORY`, if you want to see the status and logs of the Build Image Job.

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/20.png)

As we saw that our Build Job completed successfully, Now we can move to create the Job for `Deploy` docker image.

So for Deploy the Image first we need to 

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/21.png)

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/22.png)

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/23.png)

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/24.png)

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/25.png)

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/26.png)

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/27.png)

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/28.png)

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/29.png)

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/30.png)

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/31.png)

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/32.png)

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/33.png)

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/34.png)

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/35.png)

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/36.png)

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/37.png)

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/38.png)

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/39.png)

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/40.png)

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/41.png)

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/42.png)

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/43.png)

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/44.png)

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/45.png)

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/46.png)

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/47.png)

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/48.png)

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/49.png)

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/50.png)

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/51.png)

![](https://github.com/OT-TRAINING/buildPiper-Workshop/blob/images/images/52.png)

# Thank You

# Happy Learning