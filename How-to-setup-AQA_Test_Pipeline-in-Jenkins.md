## Overview
One way to generate and leverage the AQAvit test pipelines in Jenkins is to use the [aqaTestPipeline.groovy](https://github.com/adoptium/aqa-tests/blob/master/buildenv/jenkins/aqaTestPipeline.groovy) script.

Once you have setup this pipeline in your Jenkins server, it acts as a parent job that generates AQAvit test pipeline jobs as child jobs in Jenkins.  

The set of parameters that this 'parent job' takes are defined in the groovy script. 


The hierarchy of the job tree is determined by the parameters you provide to the AQA_Test_Pipeline, for example, this instance #254 was launched with 

- PLATFORMS=x86-64_linux 
- TARGETS=sanity.functional,extended.functional,special.functional,sanity.openjdk,extended.openjdk,sanity.system,extended.system,sanity.perf,extended.perf
- JDK_VERSIONS=17,8,22,11,21
- SDK_RESOURCES=releases

This resulted in the following test jobs being triggered.  If those jobs were not present on the Jenkins server ahead of this parent pipeline #254 being run, they would be automatically generated using a standardized naming convention which is described [here](https://github.com/adoptium/aqa-tests/wiki/Naming-Convention-for-Test-Builds-in-Jenkins).

<img width="244" alt="Screenshot 2024-05-14 at 10 04 38 PM" src="https://github.com/adoptium/aqa-tests/assets/2836948/74da19bb-f2a3-4931-956a-7107cefa76c8">

## How to Add AQA_Test_Pipeline Job in Jenkins

Work in progress.  This section to be completed soon.
