There is a customer's opinion present about what are his/her plans with the project after the course finishes.  

Problem #1: lack of time due to the accumulation of external unrelated tasks and projects.  
Problem #2: dependency on one programmer that caused problems with staying in schedule.  
Problem #3: no specific times were set for developing the application, so all of the group members were rarely present at the same time.

Changes that should've been made: 
* should have managed our time better individually;  
* more frequent pushes to git so that all team members could take part;  
* should have planned out our development on the application more specifically and meet the deadlines we set for ourselves;

Changes: as this is an application that relies on random we had to omit automatic testing. It was hard to design tests that implement our core UC - making modifications on the tree - as our core UC was based on random. The tests would have only covered:  
   1. exporting statistics and verifying that something has been exported;
   2. creating a pre-made tree and testing statistics for current tree and it's export.

Because the aforementioned functionality was added when we were already over time, no automatic tests were developed and everything was verified manually. Also, it would have been impossible to test loading the tree from .dat and .txt to ensure the predefined tree is loaded, because loading requires a modification by design because the tree is changed and verifying that it's excactly the one imported is not possible.

Customer opinion:
​The possibility to acquire statistics about random processes involving spanning trees of given graphs is useful for gaining insight into processes which have to do with connectivity in communication networks etc. I hope to be able to use the software in that sense.