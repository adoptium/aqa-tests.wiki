One way to leverage the AQAvit test pipelines in Jenkins is to use the [aqaTestPipeline.groovy](https://github.com/adoptium/aqa-tests/blob/master/buildenv/jenkins/aqaTestPipeline.groovy) script.

You can setup this pipeline in your Jenkins server.  Once you have done so, it acts as a parent job that generates AQAvit test pipeline jobs as child jobs in Jenkins.

<img width="244" alt="Screenshot 2024-05-14 at 10 04 38 PM" src="https://github.com/adoptium/aqa-tests/assets/2836948/74da19bb-f2a3-4931-956a-7107cefa76c8">
