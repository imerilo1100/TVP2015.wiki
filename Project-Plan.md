### Roles in the team
* Hans Raukas - PR Manager and Developer.
* Iris Merilo - Lead Developer.
* Madis-Karli Koppel - Developer and Software Analyst.
* Indrek Pärn - Developer and Software Tester.
* Mihkel Kaasik - Developer.

### Means of communication
Our team communicates mostly over a Skype group chat, but meets up in person at least once before any given iteration.

Communication with the client is done via email and through meetings in person. Meetings will take place at least twice before any given iteration.

### Work process
* **How and using what materials is the customer going to understand what you are going to build?**
  
  Our team will explain both verbally and in writing what we intend to accomplish and which decisions we want to make. We will also showcase mock-ups of the project application to make sure that our vision of its structure matches that of our client's. As soon as we have working code, we will furthermore demonstrate the work-in-progress application to the client.

* **How do you determine that the customer is accepting your solution proposal?**

  The client will receive regular feedback (minimally once a week, and every time a more drastic functional or interface change is proposed) regarding the project from our team. Any solutions we offer will be adjusted to better fit the client's vision or discarded according to the client's will if they are not accepted in the proposed form.

* **How are you internally going to build the accepted solution (who assigns the tasks, who is going to implement it, will the tests be written, will code be reviewed, who is going to verify, who is doing the validation, etc)?**

  We will let every team member have a say in which tasks they prefer and assign them accordingly if we can. If we cannot assign all the tasks taking preference into account, then we will do it on a "first pick" basis, meaning whoever called out a task first will get to do it. Every time a team member starts to work on a task, they will let all other team members know (over the Skype group) what they are they doing and which parts of the source code will be altered in the process (to avoid additional work in eliminating code conflicts and two members of the team redundantly performing the same task). 
  Once any functional piece of code is finished and committed, it will be looked over by at least one other team member to ensure that the code is comprehensible and structurally sound; if the individual who is doing the code reading gets any questions, it is up to the writer of the code to explain their solution. In addition, manual tests will be written to test the behavior and performance of the code in practice.

* **When do you consider something ready to be published to the customer for review?**

  We consider something ready to be reviewed by the client when we have working code that demonstrates at least one observable change or additional functionality without crashing.

* **How do you gather feedback from the customer and/or end users?**

  We will gather feedback from the client in person or over email.

* **What is the definition of DONE on a task?**

  A task is done when the required functionality has been implemented, tested (depending on the task),  reviewed by all other team members, and the client has accepted our solution for this part of the project.

### **Scope**
* Phase 0 (1st iteration, ends 21. September)
     * Establish project requirements (functional and non-functional).
     * Create project base structure. 
     * Research different tree implementations.
* Phase 2 (first part of 2nd iteration)

21 September: 1st iteration (two weeks)
12 October: 2nd iteration (three weeks)
9 November: 3rd iteration (four weeks)
7 December: 4th iteration (four weeks) 

* Phase 0a: Produce a prototype which just creates a spanning tree and modifies it, without any visualization
    * Implement reading the initial graph from a text file.
    * Implement an algorithm for producing a spanning tree from an arbitrary graph.
    * Implement the modification process.
* Phase 0b: Produce a prototype which draws a given spanning tree.
    * Design the layout for displaying the trees.
    * Implement said design.
* Phase 0c: Amend the code in 0b to visualize one modification step.
* Phase 1: Combine all of the above to obtain the first version of the program.
* Phase 2a: Add functionality for gathering some statistical data.
    * Implement functions for retrieving data (# of leaves, diameter, depth) from input trees.
* Phase 2b: Add functionality for visualizing the statistical data.
    * Make a separate pane from the part of the window displaying the tree to show statistics.
    * Separate it into two, one for statistics about individual trees, one for the average and standard deviation.
    * Plug in the statistics.
* Phase 3: Combine 2a and 2b to obtain the 2nd version of the program.
* Phase 4: Design and implement an interface into which future developer can plug functions for gathering and visualizing additional data. This makes the program inherently extendible. Test the interface by plugging in a couple more statistical data.
    * Design the interface.
    * Test the interface by implementing the current statistics and plugging them in instead of the current "hard coded" statistics.