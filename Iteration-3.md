## Contents of iteration 3
* [Build](https://github.com/imerilo1100/TVP2015/wiki/Iteration-3#build)
* [CI](https://github.com/imerilo1100/TVP2015/wiki/Iteration-3#ci)  
* [Automated tests] (https://github.com/imerilo1100/TVP2015/wiki/Iteration-3#automated-tests)  
* [Issue tracker](https://github.com/imerilo1100/TVP2015/issues?q=is%3Aopen+is%3Aissue+milestone%3A%223rd+Iteration%22)  
* [Requirements] (https://github.com/imerilo1100/TVP2015/wiki/Use-Cases)  
* [Scope] (https://github.com/imerilo1100/TVP2015/wiki/Project-Plan#scope)  
* [Release notes](https://github.com/imerilo1100/TVP2015/wiki/Iteration-3#release-notes)
* [App: core functionality] (https://github.com/imerilo1100/TVP2015/wiki/Iteration-3/_edit#app-core-functionality)   
* [App: usable] (https://github.com/imerilo1100/TVP2015/wiki/Iteration-3/_edit#app-usable)  
* [App: bugs] (https://github.com/imerilo1100/TVP2015/issues?q=is%3Aopen+is%3Aissue+label%3Abug)  

---

### Build
Most of it stays the same from the [previous iteration](https://github.com/imerilo1100/TVP2015/wiki/Iteration-2#build), with the addition of running tests, which can be accomplished by executing command `mvn test`.

### CI
The continuous integration service used by our project is [Travis CI](https://travis-ci.org/). The build history can be viewed from [HERE](https://travis-ci.org/imerilo1100/TVP2015/builds). Each time something is pushed to the Github repo, Travis builds the program and runs the tests and if it succeeds, it uploads an executable file for public use, which can be accessed from the [front page](https://github.com/imerilo1100/TVP2015).

### Automated tests
Unit tests have been written for the following functionality: modifying a tree. The tests are run by Travis CI on every push to the Github repo. To manually execute the tests, run `mvn test` in the directory, where `pom.xml` resides.

### Release notes
The following new functionality has been implemented since the last iteration.
* Tree parameters
   * number of leaves
   * maximum degree
* Statistics for all the tree parameters
   * average
   * standard deviation

Known bugs include:
* partial implementation of moving the nodes around
* [fast-forward mode redraws the tree before modifying the tree](https://github.com/imerilo1100/TVP2015/issues/35)

### App: Core functionality

### App: Usable


