The team has gone through the project lifecycle and evaluated the progress. You have presented your thoughts on what should have been done differently, what decision should have been made at which stages, what went well, what kind of changes were made and what triggered those changes. There is a customer's opinion present about what are his/her plans with the project after the course finishes.  

Problem #1: lack of time due to the accumulation of external unrelated tasks and projects.  
Problem #2: dependency on one programmer that caused problems with staying in schedule.  

Changes that should've been made: more frequent pushes to git so that others could also take part.   

Changes: as this is an application that relies on random we had to omit automatic testing. There was hard to design tests that implement our core UC - making modifications on the tree as this was based on random. Test would've only covered:  
1. exporting statistics and verifing that something has been exported  
2. creating a pre-made tree and testing statistics for current tree and it's export.   
but as this functionality was added when we were already over time, no automatic tests were developed, everything was verified manually. Test loading the tree from .dat and .txt so that the pre defined tree is loaded would've been a no go as loading requires a modification by design.  