Ultimately, the purpose of the finished project is to help researchers in discrete math in the
analysis of the properties of random spanning trees. Based on the statistical data, conjectures
can be made about how the observed parameters behave.

1. The desktop application (later on referred to as "app") must be able to create or load an initial tree.     
1.1. Generate an arbitrary initial tree with the specified number of nodes. 


1. The desktop application (later on referred to as "app") must allow reading an input tree (undirected and
unweighted) from a plain text file with the specified format.  
2. The app must be able to produce a [spanning tree](https://en.wikipedia.org/wiki/Spanning_tree) (the main working object of the app) from an arbitrary input graph. The choice by which the spanning tree is produced doesn't matter and is left for the implementer do decide (either depth-first, breadth-first traversal or a third option).
3. A modification must be executable on the spanning tree. The modification works like this: delete a random
edge between two nodes, yielding two subtrees, after which pick a random node from each subtree (not the same
ones between which the edge was deleted) and connect them with an edge, resulting in a valid tree.
4. Each tree the modification is executed upon, must be preserved.
5. The app should display one tree at a time. 
6. The app should allow browsing through the modified trees, both one by one and in fast-forward mode.
7. The relative position of the nodes must stay the same when browsing through the trees.
8. The displayed tree must be rearrangable in a drag-and-drop fashion of the nodes, while preserving the
edges.  
9. Alongside the displayed tree, the app should show statistics about the current tree and statistics about
all the trees.
10. The individual tree statistics should include the diameter, maximum degree, depth and number of leaves.
11. The statistics over all the trees should show the average and standard deviation of all the parameters of
the individual trees.
12. Upon clicking on any of the statistics, a new window with a diagram inside it about the statistic should
pop up.
13. There must be an option to export statistics to a human readable .csv file, where one line represents one tree.
14. There must be a list from where user can select which modification to perform on the tree. Only one modification can be active at a time.  
15. App must be programmed in a way that new modifications and statistics can be added programmatically by only creating a function in java.
 
