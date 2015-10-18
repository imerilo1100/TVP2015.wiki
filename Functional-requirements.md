Ultimately, the purpose of the finished project is to help researchers in discrete math in the
analysis of the properties of random spanning trees. Based on the statistical data, conjectures
can be made about how the observed parameters behave. The [detailed requirements](https://github.com/imerilo1100/TVP2015/wiki/Use-Cases) (in the form of use cases).

1. The desktop application (later on referred to as "app") must be able to create or load an initial [spanning tree](https://en.wikipedia.org/wiki/Spanning_tree) (the main working object of the app).     
  1.1. Generate any arbitrary initial tree (can be hardcoded for first implementation).     
  1.2. Generate an arbitrary initial tree with the specified number of nodes and/or edges.     
  1.3. Load a pre-generated or previously saved tree object.     
  1.4. Construct a spanning tree object from a plain text file with the specified format. If the text file does not specify a valid tree, an error will be given.   
  1.5. Allow the user to manually construct an initial tree (optional).    
2. Random modifications must be executable on the spanning tree, one at a time.     
  2.1 Relocating a random edge. The implementation must be equivalent to picking a random edge not in the graph, adding it to the tree, and then removing any conflicting edges (that would result in loops) without breaking the tree into sub-trees.     
  2.2. Other modifications the user can select from (optional; to be specified by the client). 
3. The app must have a graphical user interface (GUI) consisting of two parts: a canvas for displaying trees (right), and a statistics area (left). 
4. The statistics area shows statistics about the current tree (top) and about all trees since the initial tree (bottom).   
5. The statistics for the current tree must include:       
  5.1. diameter      
  5.2. maximum degree            
  5.3. number of leaves. 
6. The statistics across all trees since the initial tree must, for each parameter displayed for the current tree, include:     
  6.1. average        
  6.2. standard deviation    
7. It must be possible to perform certain operations with the statistics.     
  7.1. Upon clicking any statistic for all trees since the initial tree, a new window with a diagram inside it about the statistic must pop up.        
  7.2. There must be an option to export the statistics to a human-readable text file.  
  7.3. There must be an option to export data about the tree to a human-readable text file
8. On the canvas, only one tree is displayed at a time.
9. The user can select how many modifications are performed and how quickly (from a toolbar at the upper edge of the canvas for displaying trees).          
  9.1. One modification for a click of a button or key-press. (DEFAULT)         
  9.2. In fast-forward mode, where the app must perform modifications as quickly as possible on the given hardware. In this instance, it is not necessary to visually display each subsequent tree (the current tree must be drawn when the app is no longer in fast-forward mode). There are two variations of the fast-forward mode.     
    9.2.1. The app must stay in fast-forward mode until the user tells it to stop or selects another mode.     
    9.2.2. The app must perform n modifications (n specified by user) in fast-forward mode and then stop automatically.      
  9.3. Timed-step - the program must perform one modification each time a specified amount of time has passed since the last (optional).
10. Restrictions to drawing trees:        
  10.1. The relative position of the nodes must stay the same when browsing through the trees.       
  10.2. The nodes of the displayed tree must be rearrangeable in a drag-and-drop fashion, while preserving the
edges (when the appropriate tool has been selected from the toolbar).         
  10.3. Given the default window size (1000x650), the nodes of an arbitrarily generated tree of 1000 or below nodes do not overlap. 
11. It must be possible to save or export a tree.        
  11.1. As a Java object.     
  11.2. As text file.   
  11.3. When saving, node position must be saved also!
12. If more than one type of modification has been implemented, allow the user to choose the type of modification from a list on the toolbar (optional). 
13. It must be possible to add new types of statistics to the app by only creating one new Java class that implements the Statistics interface. 
