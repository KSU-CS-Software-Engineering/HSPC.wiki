We were notified from one of the Software Testing Teams that a bug was found when creating Events. An event may be created at a past date.

Steps to reproduce:  
1. Login as an Admin.  
2. Select **Events** and enter information into the fields.  
3. When selecting date/time, select a point in the past.  
4. An event is now created in the past.  

Reference:   
[Software Testing | Bugs Reference](https://github.com/KSU-CS-Software-Engineering/HSPC/wiki/Software-Testing-%7C-Bugs-Reference)