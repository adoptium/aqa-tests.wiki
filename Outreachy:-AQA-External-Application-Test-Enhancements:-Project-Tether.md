## Project Description

This project builds upon a previous Outreachy project called "[Tweetest](https://github.com/adoptium/aqa-tests/wiki/Outreachy-Simplify-and-Gamify-External-Tests-Project:-Tweetest)".  We run the functional test suites of third-party Java applications using the OpenJDK binaries that we produce.  This category of testing allows us to verify that the largest and most broadly used applications run well with our binaries.  We do this testing in Docker containers, so we can also verify that things are running well inside of containers.  Ultimately this form of testing is not just a way to verify proper running of applications in containers using our binaries, but also as a way to connect with the open-source projects that produce, maintain and test these applications.  This project intends to clean-up our CI/CD pipeline of these application tests to a point where they are running cleanly on many of the platforms for which we produce binaries.  This will allow us to reach out to the open-source communities, create stronger relationships and engage them in keeping these external tests healthy, up-to-date and running smoothly.

## Some learning materials that will be useful
The initial issue to add external tests to the repository:
- https://github.com/adoptium/aqa-tests/issues/172

External tests README (goals of these tests):
- https://github.com/adoptium/aqa-tests/tree/master/external#external-third-party-container-tests

Become familiar with Docker:
- FreeCodeCamp Docker Tutorial / https://www.youtube.com/watch?v=fqMOX6JJhGo

Link to Project Tether Q&A session:
- Q&A session [recording](https://bluejeans.com/s/jQjvdkMT7zX)


## Participants

Interns: Joan Njeri, Azah Norbline

Mentors: Lan Xia, Sophia Guo, Joey Li, Longyu Zhang and Shelley Lambert
