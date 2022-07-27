If the platform is quite similar to other platforms, this is a relatively straight-forward task.  Changes need to be made in the following files:

1. [aqa-tests/buildenv/jenkins/openjdk_tests](https://github.com/adoptium/aqa-tests/blob/master/buildenv/jenkins/openjdk_tests) file, by adding the new platform to the PLATFORM_MAP (see this [PR](https://github.com/adoptium/aqa-tests/pull/3670) as an example)
1. [TKG/resources/buildPlatformMap.properties](https://github.com/adoptium/TKG/blob/master/resources/buildPlatformMap.properties) (see [PR](https://github.com/adoptium/TKG/pull/322) as example)
1. [TKG/resources/ottawa.csv](https://github.com/adoptium/TKG/blob/master/resources/ottawa.csv)
(see [PR_1](https://github.com/adoptium/TKG/pull/332) and [PR_2](https://github.com/adoptium/TKG/pull/334) as an example. Note: we intend to add default entries (WIP), to avoid need for this in future).


This will cover basic running of many tests.  For compiling native test material (which exists in openjdk and system test material), a few additional changes may be needed, if the platform needs specific compiler args or configuration.

TODO: share links to PRs for examples of these changes (in aqa-systemtest/STF).