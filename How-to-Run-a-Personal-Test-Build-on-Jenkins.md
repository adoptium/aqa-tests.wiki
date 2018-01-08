# How to run a personal test build in AdoptOpenJDK


## Using [AdoptOpenjdk test_personal](https://ci.adoptopenjdk.net/view/work%20in%20progress/job/test_personal/) to test your new CS or rerun a test.

* Click [Build with Parameters](https://ci.adoptopenjdk.net/view/work%20in%20progress/job/test_personal/build?delay=0sec) and set your own parameters: 
	*  personalRepo : your personal repo (in other words, your fork of openjdk-tests)
	*  personalBranch : the branch with your own changeset (the branch off of your fork)
	*  PLATFORM
	*  JAVA_VERSION
	*  JVM_VERSION
	*  TESTPROJECT : by default is to leave this field blank so that **all** test projects are compiled. Can set openjdk_regression, systemtest, performance, jck, thirdparty_containers, in certain cases where you only wish to compile one directory
	*  TARGET: by default is runtest, which means run all tests. Note this is related with TESTPROJECT. If TESTPROJECT is set as a specific one, the target must be set as the target or sub-target of that specific project. For example if TESTPROJECT=openjdk_regression, the target would be something like jdk_math_SE80_0
	*  MACHINE_LABEL: needs to be co-ordinated with your PLATFORM choice, if you want to test on x64_mac, then choose mac&&x64&&test
	*  SDK_RESOURCE: relates to which build you wish to test (will need to provide additional info based on your choice)
	*  UPSTREAM_JOB_NAME
	*  UPSTREAM_JOB_NUMBER
	*  CUSTOMIZED_SDK_URL

## Common scenario: Re-include and Rerun an openjdk regression test that was failing
* rerun a test or a group of tests in openjdk_regression (take test javax/xml/ws/8172297/Main.java, group jdk\_other for example)
	*  comment out or delete the line that contains the previously excluded test, in this example, "javax/xml/ws/8172297/Main.java	119 generic-all" in ProblemList\_JVM\_VERSION.txt (currently only ProblemList_openjdk8.txt is available, others are empty files)
	*  Set TESTPROJECT=openjdk\_regression, and TARGET=jdk\_other\_SE80\_0 - and this will run the group of tests defined in the jdk_other group
		
*   The current granularity that we have set for the openjdk regression tests, is to the group level.  If you want a finer granularity, as in, if only want to run a specific test, you can temporarily change the [playlist.xml](https://github.com/AdoptOpenJDK/openjdk-tests/blob/master/openjdk_regression/playlist.xml) file in your branch by updating the line: $(Q)$(JTREG_TEST_DIR):jdk_other$(Q); \ to $(Q)$(JTREG_TEST_DIR)/javax/xml/ws/8172297/Main.java$(Q); \
*   If you want to run a directory of tests (a subset of those contained within the test group jdk_other), update the line: $(Q)$(JTREG_TEST_DIR):jdk_other$(Q); \ to $(Q)$(JTREG_TEST_DIR)/javax/xml/ws/$(Q); \