## Graduated Testing
Our goal is to employ graduated testing to optimize our use of the machine resources at our disposal.  This is accomplished by tagging the tests by level, and choosing to run the 'sanity' level nightly, and the 'sanity' + 'extended' level against the release builds.  Each test target may contain many tests, sometimes 1000's.  

Some targets are rerun with variations of command-line options, in those cases, the number of tests are recounted, as the new input creates a unique test (a different code path is tested).  In the case of system/load tests, some tests are run repeatedly (in some cases 100's to 10,000's of times).

The numbers vary slightly depending on the jdk version and platforms, but for the purpose of this wiki, we will document the average/common numbers and add notes for exceptional differences.

**sanity = nightly** (Triggered by nightly pipelines) <br/>  

**extended = weekly** (Triggered via Jenkins schedule/cron to utilize machine farm during quiet periods on the weekend) <br/>

**sanity + extended = per release** (sanity triggered automatically, extended triggered manually at present, eventually to be triggered by release pipelines when we have sufficient machine resources) <br/>  

## Test Numbers 
| Test group   | # of sanity targets     | # of sanity tests  | # of extended targets   | # of extended tests | Platforms | Notes  |
|----------------|----------------|-----------|------------------------------|----------------|----------|----|
|openjdk| 8 | ~1860 | 23 | ~2260 | all | jdk_custom and langtools_custom targets allow for running individual test classes | 
|system| 89 | 4454 (bare number) / ~20,000 (with variants) | 27| 482 (bare number) / ~5000 (with variants) | all |total: 4936 (bare number)/ 25,040 (with variants) / 31,727,361 (variants with repetitions), extended: 11 targets all jdk impls, 16 are openj9 specific | 
|external|5| ~25,000 | 12 | ~60,000   |xLinux_docker, plinux_docker | sanity targets are microprofile tcks (which are actually being run nightly), extended are functional suites from applications  | 
|perf| 8 |  | 25 | | all | microbenches are in special.perf  | 
|functional| 301 | ~25,000 | 364 | ~3250 | all |not enabled in automated runs at AdoptOpenJDK, used only in Grinders for now (running nightly at openj9)| 

This wiki does not include the compliance test numbers in the listing (typically 70,000-90,000 tests per release, varies by jdk version). 

## Details on Test Sub-groups
### openjdk test group
For the most up-to-date view of these subgroups, please refer to the [playlist](https://github.com/AdoptOpenJDK/openjdk-tests/blob/master/openjdk_regression/playlist.xml).  The openjdk group is divided into sub-targets, aligned with the jtreg test targets with which many people are already familiar.  

| openjdk sanity targets  | openjdk extended targets  | Notes |
|----------------|----------------|-----------| 
|jdk_math, jdk_math_jre, jdk_lang, jdk_io, jdk_net, jdk_nio, jdk_util, jdk_rmi, jdk_security1 | jdk_custom, langtools_custom, hotspot_all, hotspot_all_SE100, hotspot_jre, jdk_beans, jdk_other, jdk_security2, jdk_security3, jdk_security4, jdk_text, jdk_time, jdk_management, jdk_jmx, jdk_tools, jdk_jdi, jdk_jfr, jdk_awt (only enabled on linux platforms), jdk_swing (only enabled on linux platforms), jdk_sound (disabled) | extended: 2 targets only enabled on linux platforms (awt, swing), 1 target disabled (sound), 3 targets are hotspot specific, not used for openj9 testing (hotspot_all, hotspot_all_SE100,  hotspot_jre)| 


### system test group
| system sanity targets | system extended targets | Notes |
|----------------|----------------|-----------| 
|ClassLoadingTest -- runs 3 tests (*3000 times) <br/>MauveSingleThreadLoadTest  -- 4619 tests (* 500 times)  <br/>MauveSingleInvocationLoadTest -- 4619 tests<br/>MauveMultiThreadLoadTest -- 4619  tests (* 1000 times) with at least 3 threads <br/>NioLoadTest - 11 tests (* 10 times), using at least 2 threads  <br/>LambdaLoadTest - 14 tests (* 200 times), threads = 2 <br/>DaaLoadTest_daa1 - 19 tests (100 times)<br/>DaaLoadTest_daa2 - 28  tests(150 times) <br/>DaaLoadTest_daa3 - 1 test (300 times) <br/>TestJlmLocal - 1<br/>TestJlmRemoteClassAuth - As a server workload : run minimix load run (31 + 4 + 39 + 1) = 75 tests * 300000 times <br/>TestJlmRemoteClassNoAuth - As a server workload : run minimix load run (31 + 4 + 39 + 1) = 75 tests * 300000 times <br/>TestJlmRemoteMemoryAuth - As a server workload : run minimix load run (31 + 4 + 39 + 1) = 75 tests * 300000 times <br/>TestJlmRemoteMemoryNoAuth - As a server workload : run minimix load run (31 + 4 + 39 + 1) = 75 tests * 300000 times <br/>TestJlmRemoteNotifierProxyAuth - As a server workload : run minimix load run (31 + 4 + 39 + 1) = 75 tests * 300000 times <br/>TestJlmRemoteThreadNoAuthTest - As a server workload : run minimix load run (31 + 4 + 39 + 1) = 75 tests * 300000 times <br/>TestJlmRemoteThreadAuth- As a server workload : run minimix load run (31 + 4 + 39 + 1) = 75 tests * 300000 times <br/>TestIBMJlmLocal - 1<br/>TestIBMJlmRemoteClassAuth - As a server workload : run minimix load run (31 + 4 + 39 + 1) = 75 tests * 300000 times <br/>TestIBMJlmRemoteClassNoAuth - As a server workload : run minimix load run (31 + 4 + 39 + 1) = 75 tests * 300000 times   <br/>TestIBMJlmRemoteMemoryAuth - As a server workload : run minimix load run (31 + 4 + 39 + 1) = 75 tests * 300000 times <br/>TestIBMJlmRemoteMemoryNoAuth - As a server workload : run minimix load run (31 + 4 + 39 + 1) = 75 tests * 300000 times <br/>TestIBMJlmRemoteNotifierProxyAuth - As a server workload : run minimix load run (31 + 4 + 39 + 1) = 75 tests * 300000 times <br/>TestIBMJlmRemoteThreadNoAuth- As a server workload : run minimix load run (31 + 4 + 39 + 1) = 75 tests * 300000 times <br/>TestIBMJlmRemoteThreadAuth- As a server workload : run minimix load run (31 + 4 + 39 + 1) = 75 tests * 300000 times <br/>Modularity tests - 38<br/><br/>Test running in ConcurrentScavenge mode:<br/>ClassLoadingLoad test - runs 3 test (*3000 times)<br/>LambdaLoadTest - 14 (* 200 times), threads = 2<br/>mathLoadTest_autosimd - 39 (* 4000 times)<br/>MathLoadTest_bigdecimal = 63 (* 50 times)<br/>DaaLoadTest_daa1 - 19 (*100 times)<br/>DaaLoadTest_daa2 - 28  (*150 times)<br/> DaaLoadTest_daa3 - 1 (*300 times)<br/>MauveSingleThreadLoadTest  -- 4619 (* 500 times)<br/>MauveSingleInvocationLoadTest -- 4619<br/>MauveMultiThreadLoadTest -- 4619  (* 1000 times) with at least 3 threads<br/> |  ConcurrentLoadTest -- runs 28 tests (*20 tests)<br/>DirectByteBufferLoadTest -- runs 1 test (DirectMemoryTest)<br/> LangLoadTest -- runs 31 tests (*100 times)<br/>LockingLoadTest -- runs 2 tests<br/>MathLoadTest_all  -- 3 tests (*50 times) + 63 tests (*50 times) + 39 tests (*4000 times)<br/>UtilLoadTest - 4 tests (* 500 times), using at elast 2 threads)<br/> DaaLoadTest_all  - 48 tests(150 times) <br/>HCRLateAttachWorkload - run minimix load run (31 + 4 + 39 + 1) = 75 tests, with 3 threads<br/>JdiTest - 1 test<br/>HeapHogLoadTest - run minimix load run (31 + 4 + 39 + 1) = 75 tests, 150 times, with at least 2 threads<br/> ObjectTreeLoadTest - 2 tests (* 150 times) with 2 threads at least <br/><br/>SharedClassesAPI  - run minimix load run (31 + 4 + 39 + 1) = 75 tests, at least 3 threads<br/>SharedClassesWorkload - run minimix load run (31 + 4 + 39 + 1) = 75 tests, * 300 times, with at least 3 threads<br/>SharedClassesWorkloadTest_Softmx_Increase - 1 test<br/> SharedClassesWorkloadTest_Softmx_IncreaseDecrease  - 1 test<br/>SharedClassesWorkloadTest_Softmx_Increase_JitAOT - 1 test<br/> SharedClasses.SCM01.SingleCL - 1<br/>SharedClasses.SCM01.MultiCL - 1<br/>SharedClasses.SCM01.MultiThread - 1<br/>SharedClasses.SCM01.MultiThreadMultiCL - 1<br/>SharedClasses.SCM23.MultiCL - 1<br/>SharedClasses.SCM23.SingleCL - 1<br/>SharedClasses.SCM23.MultiThreadMultiCL - 1<br/>SharedClasses.SCM23.MultiThread - 1<br/><br/>Test running in ConcurrentScavenge mode: <br/>MathLoadTest_all  -- 3 (*50 times) + 63 (*50 times) + 39 (*4000 times)<br/>DaaLoadTest_all = 48 (*150 times)<br/> | |

### external test group
| external sanity targets | external extended targets | Notes |
|----------------|----------------|-----------| 
| openliberty_microprofile_tck<br/>thorntail_microprofile_tck (a.k.a. wildfly): 395 testcases (metrics TCK FAT : 151, config TCK FAT : 53, fault-tolerance TCK FAT : 107, restclient TCK FAT : 56, openapi TCK FAT : 28, where FAT is Functional Acceptance Test)   <br/>payara_microprofile_tck (derived from Glassfish): 683 testcases (Matrics TCK : 150, Config TCK : 125, Fault tolerance TCK : 186, OpenAPI TCK : 222)<br/>  |jenkins_test<br/>wildfly_test<br/>lucene_solr_nightly_smoketest<br/>kafka_test<br/>elasticsearch_test<br/>scala_test<br/>tomcat_test<br/>derby_test_junit_all   | 

### perf test group
| perf sanity targets | perf extended targets | Notes |
|----------------|----------------|-----------| 
|dacapo-eclipse, dacapo-h2, dacapo-lusearch-fix, idlemicrobenchmark|remaining 8 dacapo benchmarks and 18 renaissance benchmarks| | 