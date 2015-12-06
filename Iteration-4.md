[Grading criteria](https://courses.cs.ut.ee/2015/tvp/fall/Main/Fourth-iteration)
[Grading Gdoc](https://docs.google.com/spreadsheets/d/1hZIn-1szaxXn8qGj1CWUV0MxM6uIo7MvrFdKwirbZso/pub?output=html#)
##Contents of iteration 4

* [Release notes](https://github.com/imerilo1100/TVP2015/wiki/Iteration-4#release-notes)  

* [Response to the review](https://github.com/imerilo1100/TVP2015/wiki/Iteration-4#response-to-the-review)

* [Ease of Use](https://github.com/imerilo1100/TVP2015/wiki/Iteration-4#ease-of-use)

* [Automatic tests](https://github.com/imerilo1100/TVP2015/wiki/Iteration-4#automatic-tests)

* [Build](https://github.com/imerilo1100/TVP2015/wiki/Iteration-4#build)  

* [CI](https://github.com/imerilo1100/TVP2015/wiki/Iteration-4#ci) 

* [Func tests](https://github.com/imerilo1100/TVP2015/wiki/Iteration-4#func-tests)  

* [NFR tests](https://github.com/imerilo1100/TVP2015/wiki/Iteration-4#nfr-tests)

* [Collaboration infrastructure](https://github.com/imerilo1100/TVP2015/wiki/Iteration-4#collaboration-infrastructure)  

##Release notes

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
* fast-forward mode redraws the tree before modifying the tree  
* Could do with some more testing code  
* (Most of this is really nitpicking, not actual problems:)  
* Some anonymous inner classes (event handling code) could be replaced with lambda expressions to improve readability.  
* Some methods/variables could have weaker access (e.g in class Buttons, "protected" could be changed to "private"). 
* There are a few methods that are currently not used.  
* "Magic numbers" in some places (spotted in CreateTree and StatisticsInfoPopup for example).  
* In current tree statistics "Nodecount" and "Leafcount" would make more sense as integral values as opposed to having   fractional parts (as they do currently).  

Suggestions:  
* FXML and scenebuilder for better separation of application view and logic    
Would require a redo of the project. Currently the project fills all requirements and is done in JavaFx, no additional   separation is required.  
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

##Func tests  

##NFR tests  

##Collaboration infrastructure  



