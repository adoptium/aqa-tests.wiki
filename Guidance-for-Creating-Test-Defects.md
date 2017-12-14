There are a couple of steps to creating a useful test defect that we would like people to follow:

1) Checking whether a defect already exists in another bug tracking system (and linking to that defect, if it does).

2) Using a bug template when filling out the details of the defect, to help others triage and fix the defect.  As some of the issues in this repo are for enhancements, we will not at this time provide this as the default template.  For now, when reporting a test failure, cut and paste this text into the issue and provide as much of the details as possible (in future, we can update the test reporting system to supply this information in this format as output of the test):

```
Testsuite name:
Test name(s):
Product(s) tested:
OS/architecture:
Platform specific: [yes|no]

Reproducibility:[always|intermittent],[single-run|group-run]
Reproducible on machine: [machineInfo, if reproducible on a particular machine]
Regression: yes|no|unsure [notes, if yes, what build introduced]

Exception/Error from Log:
Error log file (if available): link to the file

Steps to reproduce:
```