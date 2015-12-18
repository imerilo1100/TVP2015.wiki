afted deadline: removed NFR-s that were not tested, release notes
[Grading criteria](https://courses.cs.ut.ee/2015/tvp/fall/Main/Fourth-iteration)
[Grading Gdoc](https://docs.google.com/spreadsheets/d/1hZIn-1szaxXn8qGj1CWUV0MxM6uIo7MvrFdKwirbZso/pub?output=html#)
##Contents of iteration 4

* [Release notes](https://github.com/imerilo1100/TVP2015/wiki/Iteration-4#release-notes)  

* [Response to the review](https://github.com/imerilo1100/TVP2015/wiki/Iteration-4#response-to-the-review)

* [Ease of Use](https://github.com/imerilo1100/TVP2015/wiki/Iteration-4#ease-of-use)

* [Automatic tests](https://github.com/imerilo1100/TVP2015/wiki/Iteration-4#automatic-tests)

* [Build](https://github.com/imerilo1100/TVP2015/wiki/Iteration-4#build)  

* [CI](https://github.com/imerilo1100/TVP2015/wiki/Iteration-4#ci) 

* [Func tests](https://github.com/imerilo1100/TVP2015/wiki/Functional-requirements-tests)  

* [NFR tests](https://github.com/imerilo1100/TVP2015/wiki/Iteration-4#nfr-tests)

##Release notes
Added functionality:    
Save and load tree - Saves/loads a tree to/from a .dat file. Clicking on "save" opens a popup that has options to "browse" the save location and name the file. When not selecting a location and selecting only name the file will be saved in the location of the application. Then clicking on "save" saves the three to the defined location. Load works the same way. When only specifing the name it loads from application directory. When selecting an incorrect file nothing will be loaded.  

Export statistics - Statistics are saved as a .csv file where the row separator is ";" and line is separated by "\n". Click on "export" to open an export pop up. Statistics for current tree" only exports the statistics visible under "Export statitsics for current tree". Selecting "Export statistics for all trees" exports statistics for all trees. These statistics are visible under "Statistics for all trees" when clicking on each statistic. Select "browse" to browse for a location or select only name to export to application directory. " Clicking on "export" exports the statistics.  

Export tree - Tree will be exported to a .txt file. Click on "export" to open the export pup up. Select "Export the current tree" and select location with "browse". If no location is selected, the default location is application directory. Pressing on "export" creates the text file where "X (x0,y0) [0-0 (x1,y1) [0-1 (x2, y2)...][1-0 (xm, ym)...]]. (xn,yn) are the coordinates, X defines the root and nodes names are in format "Integer - Integer".

Import tree - tree will be loaded from a .txt file. Will be working correctly once the parser is finalized.

##Response to the review  
Code review:  
* Code is clean, well-commented, and easy to follow  
No response needed  
* No apparent design issues, anti-patterns or blatantly inefficient code  
No response needed  
* No new bugs found, only known bugs already listed in the wiki  
No response needed  
* moving nodes does not move edges until the next randomizing step has been taken  
See response in suggestions.  
* are nodes supposed to be able to be moved on the statistics area on the left side?   
No, will append a bounding box for this.  
* fast-forward mode redraws the tree before modifying the tree  
As per design, trees are modified in a separate thread and that sometimes finishes before the do not update tree is called.  
* Could do with some more testing code  
* (Most of this is really nitpicking, not actual problems:)  
* Some anonymous inner classes (event handling code) could be replaced with lambda expressions to improve readability.  
**Iris?**  
* Some methods/variables could have weaker access (e.g in class Buttons, "protected" could be changed to "private").  
**Iris?** 
* There are a few methods that are currently not used.  
**True, as per ucdetector, methods countNodesAndLeaves and countLeaves in BasicStatistics.java are not used.**
* "Magic numbers" in some places (spotted in CreateTree and StatisticsInfoPopup for example).  
**Iris?**
* In current tree statistics "Nodecount" and "Leafcount" would make more sense as integral values as opposed to having   fractional parts (as they do currently).  
StatisticsInstance is set up for doubles as it is also used to calculate deviation and average. Average of two integers is most likely double.

Suggestions:  
* FXML and scenebuilder for better separation of application view and logic    
Scenebuilder is deprecated. Currently the project fills all requirements and is done in JavaFx, no additional   separation is required.  
* Moving nodes with edges: update the entire canvas when the node is moved or update the connections between the moved node and the unmoved nodes    
We already knew the issue and this will be fixed in this release.  
Installation test:  
* No project file is given, therefore the project cannot be imported. This made it harder to import the project into Eclipse.  
Same as below  
* .project file should be included in git in the code    
This is a maven project so no .project file is required. See [here](https://github.com/imerilo1100/TVP2015/blob/master/README.md#how-to-import-project-to-an-ide) for information on how to import the project.  

##Ease of Use  

##Automatic tests 

##Build  
There was nothing to add as everything is already done. Build same as in [previous iteration](https://github.com/imerilo1100/TVP2015/wiki/Iteration-3#build).

##CI  
The continuous integration service used by our project is [Travis CI](https://travis-ci.org/). The build history can be viewed from [HERE](https://travis-ci.org/imerilo1100/TVP2015/builds). Each time something is pushed to the Github repo, Travis builds the program and runs the tests and if it succeeds, it uploads an executable file for public use, which can be accessed from the [front page](https://github.com/imerilo1100/TVP2015).


##NFR tests  
1. The program must be a .jar file that can run on all desktop devices which have Java version 8 properly installed.
.jar file can be found [here](https://s3-eu-west-1.amazonaws.com/tvp2015/TVP2015-1.0-jar-with-dependencies.jar)  
Decision: PASS   
2. The program must minimally be able to store statistics from the last 10 000 modifications performed on the tree.  
NFR testcase 1:  
Steps:  
1) open the application  
2) run FastForward(1000) 10 times  
3) open statistics and check if present  
4) OR check LinkedList length    
As the application stores data in LinkedLists (see Statistics.java), the list must have a value of 10,000.  
OK result:  
Statistics for last 10 000 modifications stored.  
Actual result:  
Manual check succesful: application stores 10 000 modifications in statistics AND the list size is 10,000.  
Decision: PASS  
3. The maximum number of nodes the program can support must be at least 10 000.  
NFR testcase 2:  
Steps:  
1) create a tree with atleast 10,000 nodes  
2) perform a modification on given tree  
OK result:  
Application performs a modification.  
Actual result:  
Changed tree = CreateTree.CreateCompleteTreeOffsetCircular(5, 3, 680, 620); to tree = CreateTree.CreateCompleteTreeOffsetCircular(6, 5, 680, 620);  
Started application  
Node count: 19531  
All modifications performed with a slight delay  
Decision: PASS
4. The maximum number of nodes the program can draw must be at least 1 000.  
NFR testcase 3:  
Steps:  
1) create a new tree with at least 1,000 nodes.  
2) verify that all modifications work.  
OK result:  
Application performs a modification on the tree  
Actual result:  
Changed tree = CreateTree.CreateCompleteTreeOffsetCircular(5, 3, 680, 620); to tree = CreateTree.CreateCompleteTreeOffsetCircular(6, 3, 680, 620); in Main.java  
node count: 1093, all modifications work correctly  
Decision: PASS  
5. The program must draw a graph with 1 000 nodes in under 10 seconds.  
NFR testcase 4:  
Steps:  
1)start the program with a graph with more than 1,000 nodes.  
OK result:  
Program draws a graph with 1000 nodes in under 10 secods.  
Actual result:    
Changed tree = CreateTree.CreateCompleteTreeOffsetCircular(5, 3, 680, 620); to tree = CreateTree.CreateCompleteTreeOffsetCircular(6, 3, 680, 620); in Main.java  
ran "mvn compile"
program started in 01:29 seconds
click on "step"
modification almost instant
Decision: PASS  
6. In fast forward mode the program must do one modification in under 2 seconds.  
NFR testcase 5:  
Steps:  
1) start the application  
2) perform fast forward(1000) modification  
OK result:  
Application performs one modification in under 2 seconds  
Actual result:  
Modification almost instat  
Decision: PASS  