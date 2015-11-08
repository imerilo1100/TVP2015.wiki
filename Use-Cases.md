The [template](http://epf.eclipse.org/wikis/openup/core.tech.common.extend_supp/workproducts/use_case_22BE66E2.html) used for the use cases below, with two additional fields: related issues, referencing issues from the issue tracker, and another field, related mock-up screens, referencing screens from the [mockup](https://moqups.com/indrek92@gmail.com/avrBH4nU/).

### Use Case 1

* Name: Creating/importing the initial tree.
* Brief Description: This is the first step to using the program. The user is either going to import a tree from a text file or generate it using the program's capabilities.
* Flow of Events: 
    1. The user starts the program.
    2. The user selects one of the following methods for producing an initial tree:
        * Generate an arbitrary tree, either by specifying the number of edges/nodes or by generating a completely random tree.
        * Import a tree object saved from previous use of the program by pressing the "Import" button.
        * Import a tree from a text file by pressing the "Import" button.
        * Construct the tree node-by-node and edge-by-edge.
* Special Requirements:
    * When the tree is read from a text file, the text file must abide to a certain format or an error is produced stating that the text file is invalid.
* Preconditions: 
    * A working .jar file is downloaded from the code repo.
* Post-conditions: A textual description that defines a constraint on the system when the use case ends
    * The user ends up with one tree, which he/she can then modify/rearrange as he/she desires.
* Related issues: [13](https://github.com/imerilo1100/TVP2015/issues/13), [15](https://github.com/imerilo1100/TVP2015/issues/15), [23](https://github.com/imerilo1100/TVP2015/issues/23), [24](https://github.com/imerilo1100/TVP2015/issues/24), [25](https://github.com/imerilo1100/TVP2015/issues/25), [26](https://github.com/imerilo1100/TVP2015/issues/26)
* Related mock-up screens: [1](https://moqups.com/indrek92@gmail.com/avrBH4nU/p:ae92cab5b)

### Use Case 2

* Name: Using a random modification on a tree.
* Brief Description: After an initial tree is generated the user is going to make the program execute a random modification on the tree.
* Flow of Events: 
    1. The user starts the program.
    2. The user generates an initial tree using the program.
    3. The user selects one of the following methods of performing a modification on the tree:
        * One modification for a click of a button or key-press;
        * Fast-forward mode, where the app must perform modifications as quickly as possible on the given hardware;
        * Timed-step - the program must perform one modification each time a specified amount of time has passed since the last (optional).
* Special Requirements:
    * When the tree is read from a text file, the text file must abide to a certain format or an error is produced stating that the text file is invalid.
* Preconditions: 
    * A working .jar file is downloaded from the code repo.
* Post-conditions: A textual description that defines a constraint on the system when the use case ends
    * The user ends up with one tree, which he/she can then modify/rearrange as he/she desires.
* Related issues: [13](https://github.com/imerilo1100/TVP2015/issues/13), [14](https://github.com/imerilo1100/TVP2015/issues/14), [15](https://github.com/imerilo1100/TVP2015/issues/15), [17](https://github.com/imerilo1100/TVP2015/issues/17), [22](https://github.com/imerilo1100/TVP2015/issues/22)
* Related mock-up screens: [1](https://moqups.com/indrek92@gmail.com/avrBH4nU/p:ae92cab5b)

### Use case 3

* Name: Examining statistics for current tree.
* Brief Description: The user can examine the statistics of the current (displayed) tree.
* Flow of Events:
    1. The user selects one of the following methods of performing a modification on the tree:
        * One modification for a click of a button or key-press;
        * Fast-forward mode, where the app must perform modifications as quickly as possible on the given hardware;
        * Timed-step - the program must perform one modification each time a specified amount of time has passed since the last (optional).
    2. Statistics for the current tree appear in the upper left corner of the application window.
* Special Requirements:
    * None
* Preconditions: 
    * The program is running and has a tree to perform modifications on.
* Post-conditions:
    * The user ends up with one tree, which he/she can then modify/rearrange as he/she desires and can see the statistics for the current tree in the upper left corner of the application.
* Related issues: [19](https://github.com/imerilo1100/TVP2015/issues/19), [20](https://github.com/imerilo1100/TVP2015/issues/20), [22](https://github.com/imerilo1100/TVP2015/issues/22), [28](https://github.com/imerilo1100/TVP2015/issues/28), [29](https://github.com/imerilo1100/TVP2015/issues/29)
* Related mock-up screens: [1](https://moqups.com/indrek92@gmail.com/avrBH4nU/p:ae92cab5b)

### Use case 4

* Name: Examining combined statistics for all modifications performed on the initial tree.
* Brief Description: The user can examine the combined statistics for all modifications performed on the initial tree
* Flow of Events: 
    1. The user selects one of the following methods of performing a modification on the tree:
        * One modification for a click of a button or key-press;
        * Fast-forward mode, where the app must perform modifications as quickly as possible on the given hardware;
        * Timed-step - the program must perform one modification each time a specified amount of time has passed since the last (optional).
    2. Combined statistics for all modifications performed on the initial tree appear in the bottom left corner of the application window.
* Special Requirements:
    * None
* Preconditions: 
    * The program is running and has a tree to perform modifications on.
* Post-conditions:
    * The user ends up with one tree, which he/she can then modify/rearrange as he/she desires and can see the combined statistics for all modifications performed on the initial tree in the bottom left corner of the application.
* Related issues: [20](https://github.com/imerilo1100/TVP2015/issues/20), [21](https://github.com/imerilo1100/TVP2015/issues/21), [27](https://github.com/imerilo1100/TVP2015/issues/27), [28](https://github.com/imerilo1100/TVP2015/issues/28), [29](https://github.com/imerilo1100/TVP2015/issues/29)
* Related mock-up screens: [1](https://moqups.com/indrek92@gmail.com/avrBH4nU/p:ae92cab5b)

### Use Case 5

* Name: Exporting the statistics to a text file.
* Brief Description: The user can choose to export the statistics for the current tree and/or the combined statistics for all modifications performed on the initial tree to a human-readable text file.
* Flow of Events:
    1. The user clicks on the "Export" button located in the upper left side of the application window.
    2. A new window pops up with the following options:
        * "Export statistics for the current tree."
        * "Export combined statistics for all modifications performed on the initial tree."
        * "Export the current tree"
    3. The user chooses the "Export statistics for the current tree" and/or "Export combined statistics for all modifications performed on the initial tree." option(s).
    4. The user can choose to specify a folder where to export the statistics using the "Browse" button or have the statistics exported to a default location set by the program.
    5. The user clicks the "Done" button.
* Special Requirements:
    * None
* Preconditions: 
    * The program is running and has a tree to work with.
* Post-conditions:
    * The program remains in the same state. A human-readable text file is generated in the user specified or default location with the statistics of the current tree and the combined statistics for all modifications performed on the initial tree.
* Related issues: [31](https://github.com/imerilo1100/TVP2015/issues/31), [32](https://github.com/imerilo1100/TVP2015/issues/32), [33](https://github.com/imerilo1100/TVP2015/issues/33), [34](https://github.com/imerilo1100/TVP2015/issues/34)
* Related mock-up screens: [1](https://moqups.com/indrek92@gmail.com/avrBH4nU/p:ae92cab5b)

### Use Case 6

* Name: Examining the diagram of a statistic for all modifications performed on the initial tree.
* Brief Description: The user can examine a diagram of a statistic for all modifications performed on the initial tree.
* Flow of Events:
    1. The user clicks on any of the given statistics for all modifications performed on the initial tree in the bottom left side of the application.
    2. A new window pops up with a diagram about the statistic for all modifications performed on the initial tree.
* Special Requirements:
    * None
* Preconditions: 
    * The program is running and has a tree to work with.
* Post-conditions:
    * A new window with a diagram about the statistic for all modifications performed on the initial tree pops up, rest of the program remains in the previous state.
* Related issues: [30](https://github.com/imerilo1100/TVP2015/issues/30)
* Related mock-up screens:[1](https://moqups.com/indrek92@gmail.com/avrBH4nU/p:ae92cab5b), [2](https://moqups.com/indrek92@gmail.com/avrBH4nU/p:a978c2bed)

### Use Case 7

* Name: Exporting the current tree.
* Brief Description: The user can choose to export the current tree to a specified location.
* Flow of Events:
    1. The user clicks on the "Export" button located in the upper left side of the application window.
    2. A new window pops up with the following options:
        * "Export statistics for the current tree."
        * "Export combined statistics for all modifications performed on the initial tree."
        * "Export the current tree"
    3. The user chooses the "Export the current tree" option.
    4. The user can choose to specify a folder where to export the current tree using the "Browse" button or have the current tree exported to a default location set by the program.
    5. The user clicks the "Done" button.
* Special Requirements:
    * None
* Preconditions: 
    * The program is running and has a tree to work with.
* Post-conditions:
    * The program remains in the same state. A text file is generated at the user specified or default location with the data about the tree (node locations and edges between nodes).
* Related issues: [23](https://github.com/imerilo1100/TVP2015/issues/23), [24](https://github.com/imerilo1100/TVP2015/issues/24), [25](https://github.com/imerilo1100/TVP2015/issues/25), [26](https://github.com/imerilo1100/TVP2015/issues/26)
* Related mock-up screens: [1](https://moqups.com/indrek92@gmail.com/avrBH4nU/p:ae92cab5b)

### Use Case 8

* Name: Saving the current tree.
* Brief Description: The user can choose to save the current tree as a Java object.
* Flow of Events:
    1. The user clicks on the "Save" button located in the upper left side of the application window.
    2. The user can choose to specify a folder where to save the current tree using the "Browse" button or have the current tree saved to a default location set by the program.
    3. The user clicks the "Done" button.
* Special Requirements:
    * None    
* Preconditions: 
    * The program is running and has a tree to work with.
* Post-conditions:
    * The program remains in the same state. A .dat file (Java object) is generated at the user specified or default location with the data about the tree (node locations and edges between nodes).
* Related issues:[23](https://github.com/imerilo1100/TVP2015/issues/23), [25](https://github.com/imerilo1100/TVP2015/issues/25)