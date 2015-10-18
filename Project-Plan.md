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
* Phase 1 (first week of 2nd iteration)
     * Choose optimal tree implementation. 1h Mihkel
     * Implement (if custom) or import it (if using pre-existing library). 0,5 - 2h Hans
     * Implement a method for generating an arbitrary tree. 4h Mihkel
     * Implement a method for randomly modifying the tree. 5h Hans
     * Test methods. 3h Indrek
* Phase 2 (two last weeks of 2nd iteration, ends on 12. October)
     * Create basic project application graphical user interface. 8h Madis
     * Implement drawing of tree. 10h Iris
     * Implement calling tree modification from GUI and updating the graphical representation of the tree. 15h Iris
* Phase 3 (first half 3rd iteration)
     * Implement statistics for current tree. 4h  Indrek
     * Create placeholders for general statistics. 5h  Hans
     * Implement fast-forward mode. 2h  Madis
     * Basic tests for fast-forward mode and statistics. 1h Indrek
* Phase 4 (second half 3rd iteration, ends on 9 November)
     * Implement saving and loading of trees. 10h  Madis
     * Implement reading trees from text files and writing them down in this format. 10h  Iris
     * Test saving and loading of trees. 1h Indrek
     * Test reading trees from text files and writing them to text files. 1h Indrek
* Phase 5 (first half 4th iteration)
     * Implement statistics since initial tree.  5h Iris
     * Implement visualizing statistics. 8h Hans
     * Advanced tests for statistics. 2h Indrek    
     * Implement exporting statistics for current tree to a text file. 2h Madis    
     * Test exporting statistics for current tree. 1h Indrek    
* Phase 6 (second half 4th iteration, ends on 7 December)
     * Implement exporting statistics for all modifications performed on the initial tree. 2h Madis   
     * Test exporting statistics for all modifications performed on the initial tree. 1h Indrek    
     * Implement visual diagrams for data. 5h Iris