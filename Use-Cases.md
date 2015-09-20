### Use Case 1

* Name: Creating/importing the initial tree.
* Brief Description: This is the first step to using the program. The user is either going to import a tree from a text file or generate it using the program's capabilities.
* Flow of Events: 
    1. The user starts the program.
    2. The user selects one of the following methods for producing an initial tree:
        * Generate an arbitrary tree, either by specifying the number of edges/nodes or by generating a completely random tree;
        * Load a tree object saved from previous use of the program;
        * Load a tree from a text file;
        * Construct the tree node-by-node and edge-by-edge.
    3. The user proceeds with modifying the tree and collecting statistical data.
* Special Requirements:
    * When the tree is read from a text file, the text file must abide to a certain format or an error is produced stating that the text file is invalid.
* Preconditions: 
    * A working .jar file is downloaded from the code repo.
* Post-conditions: A textual description that defines a constraint on the system when the use case ends
    * The user ends up with one tree, which he/she can then modify/rearrange as he/she desires.
* Related issues: [13](https://github.com/imerilo1100/TVP2015/issues/13), [15](https://github.com/imerilo1100/TVP2015/issues/15)
