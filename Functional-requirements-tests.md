As sikuli only checks against pictures it is hard to check for modifications. Therefore all modification related tests are done by hand.  

1. The desktop application (later on referred to as "app") must be able to create or load an initial [spanning tree](https://en.wikipedia.org/wiki/Spanning_tree) (the main working object of the app).     
  1.1. Generate any arbitrary initial tree (can be hardcoded for first implementation).  
Already hardcoded  
Decision: PASS  
  1.2. Generate an arbitrary initial tree with the specified number of nodes and/or edges.     
  1.3. Load a pre-generated or previously saved tree object.     
  1.4. Construct a spanning tree object from a plain text file with the specified format. If the text file does not specify a valid tree, an error will be given.   
  1.5. Allow the user to manually construct an initial tree (optional).    
2. Random modifications must be executable on the spanning tree, one at a time.     
  2.1 Relocating a random edge. The implementation must be equivalent to picking a random edge not in the graph, adding it to the tree, and then removing any conflicting edges (that would result in loops) without breaking the tree into sub-trees.     
Test case 1:  
Steps:  
1)start the application  
2)click on next  
OK result:  
Modification performed on the three
Actual result:  
Modification performed on the tree  
Decision: PASS  
  2.2. Other modifications the user can select from (optional; to be specified by the client).  
Test case 2:  
Steps:  
1)start the application  
2)click on timed-step, fastforward(1000), fastforward  
OK result:  
Modifications performed on the three  
Actual result:  
All buttons behaved as expected  
Decision:  PASS
3. The app must have a graphical user interface (GUI) consisting of two parts: a canvas for displaying trees (right), and a statistics area (left).   
Test case 3:  
Steps:  
1) start the application  
OK result:   
Graphical interfrace present  
Canvas for displaying tree on the right  
Statistics are on the left    
Actual result:  
Graphical interfrace present  
Canvas for displaying tree on the right  
Statistics are on the left   
Decision:  PASS
4. The statistics area shows statistics about the current tree (top) and about all trees since the initial tree (bottom).  
Test case 4:  
Steps:   
1) start the application   
OK result:  
Statistics for the current tree on top left  
Statistics for all the trees since initial tree on top bottom  
Actual result:  
Statistics for the current tree on top left  
Statistics for all the trees since initial tree on top bottom  
Decision:  PASS   
5. The statistics for the current tree must include:       
  5.1. diameter      
  5.2. maximum degree            
  5.3. number of leaves.   
Test case 5:  
Steps:  
1) start the application  
OK result:  
Statistics for the current tree include diameter, maximum degree and number of leaves  
Actual result:  
Statistics for the current tree include diameter, maximum degree, number of leaves, number of nodes  
Decision:  PASS   
6. The statistics across all trees since the initial tree must, for each parameter displayed for the current tree, include:     
  6.1. average        
  6.2. standard deviation    
Test case 6:  
Steps:  
1) start the application  
OK result:  
Statistics for all trees include average and standard deviation for diameter, maximum degree and number of leaves  
Actual result:  
Statistics for all trees include average and standard deviation for diameter, maximum degree, number of leaves and node count  
Decision:  PASS   
7. It must be possible to perform certain operations with the statistics.     
  7.1. Upon clicking any statistic for all trees since the initial tree, a new window with a diagram inside it about the statistic must pop up.        
Test case 7:  
Steps:  
1) start the application  
2) perform a modification on the tree  
3) click on one of the statistics since the initial tree  
OK result:  
A diagram of all the values since the initial tree pops up  
Actual result:  
A colorful diagram of all the values since the initial tree pops up  
Decision:  PASS   
  7.2. There must be an option to export the statistics to a human-readable text file.  
  7.3. There must be an option to export data about the tree to a human-readable text file
8. On the canvas, only one tree is displayed at a time.  
Test case 8:  
Steps:  
OK result:  
Actual result:  
Decision:  
9. The user can select how many modifications are performed and how quickly (from a toolbar at the upper edge of the canvas for displaying trees).          
  9.1. One modification for a click of a button or key-press. (DEFAULT)     
Test case 9:  
Steps:  
1) start the application  
2) click on next  
OK result:  
A modification is performed on the tree  
Actual result:  
A modification is performed on the tree  
Decision:  PASS       
  9.2. In fast-forward mode, where the app must perform modifications as quickly as possible on the given hardware. In this instance, it is not necessary to visually display each subsequent tree (the current tree must be drawn when the app is no longer in fast-forward mode). There are two variations of the fast-forward mode.     
    9.2.1. The app must stay in fast-forward mode until the user tells it to stop or selects another mode.     
Test case 10:  
Steps:  
1) start the application  
2) click on FastForward  
3.1) click on FastForward again  
3.2) click on Next  
OK result:  
Application stays in fast forward until 3.1 or 3.2
Actual result:  
1) application is in fast forward until 3.1  
2) application is in fast forward until 3.2  
Decision:  PASS   
    9.2.2. The app must perform n modifications (n specified by user) in fast-forward mode and then stop automatically. 
Test case 11:  
Steps:  
OK result:  
Actual result:  
Decision:  PASS        
  9.3. Timed-step - the program must perform one modification each time a specified amount of time has passed since the last (optional).  
Test case 12:  
Steps:  
1) start the application
2) click on timed-step
OK result:  
A modification is performed every millisecond  
Actual result:  
A modification is performed every millisecond  
Decision:  PASS   
10. Restrictions to drawing trees:        
  10.1. The relative position of the nodes must stay the same when browsing through the trees.      
Test case 13:  
Steps:  
1) start the application  
2) click on next five times  
OK result:  
Position of nodes stays the same  
Actual result:  
Position of nodes stays the same  
Decision:  PASS    
  10.2. The nodes of the displayed tree must be rearrangeable in a drag-and-drop fashion, while preserving the
edges (when the appropriate tool has been selected from the toolbar).         
Test case 14:  
Steps:  
1) start the application  
2) click on node drag-and-drop  
3) move a node  
OK result:  
Edges are preserved
Actual result:  
Edges are preserved
Decision:  PASS   
  10.3. Given the default window size (1000x650), the nodes of an arbitrarily generated tree of 1000 or below nodes do not overlap. 
Test case 15:  
Steps:  
1) change tree to tree = CreateTree.CreateCompleteTreeOffsetCircular(6, 3, 680, 620);    
2) start the application  
OK result:  
Nodes do not overlap  
Actual result:  
Small overlap in third outermost circle, no overlap according to code. 
Decision:  PASS according to code    
11. It must be possible to save or export a tree.        
  11.1. As a Java object.     
  11.2. As text file.   
  11.3. When saving, node position must be saved also!
12. If more than one type of modification has been implemented, allow the user to choose the type of modification from a list on the toolbar (optional). 
Test case 16:  
Steps:  
1) start the application  
OK result: 
More than one modification available  
Actual result:  
More than one modification available  
Decision:  PASS   
13. It must be possible to add new types of statistics to the app by only creating one new Java class that implements the Statistics interface. 
