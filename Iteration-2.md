## Contents of iteration 2
* [Release notes](https://github.com/imerilo1100/TVP2015/wiki/Iteration-2#release-notes)
* [Build](https://github.com/imerilo1100/TVP2015/wiki/Iteration-2#build)
* [CI](https://github.com/imerilo1100/TVP2015/wiki/Iteration-2#ci)
* [Scope](https://github.com/imerilo1100/TVP2015/wiki/Iteration-2#scope)
* [Requirements](https://github.com/imerilo1100/TVP2015/wiki/Iteration-2#requirements)
* [UI proto](https://moqups.com/indrek92@gmail.com/avrBH4nU/) (external link)
* [VCS](https://github.com/imerilo1100/TVP2015/wiki/Iteration-2#vcs)
* [Issue tracker](https://github.com/imerilo1100/TVP2015/wiki/Iteration-2#issue-tracker)
* [App: use cases](https://github.com/imerilo1100/TVP2015/wiki/Iteration-2#app-use-cases)
* [App: ease of use](https://github.com/imerilo1100/TVP2015/wiki/Iteration-2#app-ease-of-use)
* [App: bugs](https://github.com/imerilo1100/TVP2015/wiki/Iteration-2#app-bugs)
* [Second iteration Courses page](https://courses.cs.ut.ee/2015/tvp/fall/Main/Second-iteration) (external link)

---

### Release notes
* The basic GUI is set up.
* Drawing the initial tree in a circular layout.
* The modification process is implemented in 4 different ways with a button for each:
   * performing it once and redrawing the tree;
   * performing it and redrawing the tree every 1 second (timed step);
   * performing it 1000 times in a row and drawing the final tree;
   * performing the modification at an one-millisecond interval (fast-forward mode), the tree is drawn when the mode is no longer active.

### Build
The build tool used for this project is [Maven](https://maven.apache.org/). All the usual maven commands apply. To build the project, run `mvn compile` in the directory where `pom.xml` resides, which compiles the source code and additionally produces an executable jar file, found in the `target` directory and executable by command `java -jar <filename>` where `<filename>` is the executable jar.

### CI
CI is waive for those teams  developing a desktop app. In this case, the grade for the "CI" criterion in iterations 2-4, will be equal to the average of the grade for "automated build" and the grade for the "automated testing".
### Scope
[Project plan - Scope](https://github.com/imerilo1100/TVP2015/wiki/Project-Plan#scope)
### Requirements
[[Detailed requirements|Use Cases]], beginning with the [3rd one](https://github.com/imerilo1100/TVP2015/wiki/Use-Cases#use-case-3).
### VCS
[Git home](https://github.com/imerilo1100/TVP2015)
### Issue tracker
[Issues](https://github.com/imerilo1100/TVP2015/issues)
### App: use cases
[UC2](https://github.com/imerilo1100/TVP2015/wiki/Use-Cases#use-case-2)
### App: ease of use
### App: bugs
Currently there are no known bugs.   
[Issue tracker, label:bug, milestone: 2nd Iteration](https://github.com/imerilo1100/TVP2015/issues?q=is%3Aopen+is%3Aissue+milestone%3A%222nd+Iteration%22+label%3Abug)