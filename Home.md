**Authors: Daniel J. Bell, Kyle C. Fairfax, Joseph E. Webster**  
**Date: August 2018 - May 2019**  

The High School Programming Contest Application is a web-based, full-stack solution to all aspects of successful registration, administration, and implementation of a High School Programming Contest. The front-end was created uses [React Boostrap](https://react-bootstrap.github.io/) & [Material-UI](https://material-ui.com/). The back-end is a custom written API which utilizes an MSSQL Database running within a [Docker](https://www.docker.com/) container. The entirety of our development and progress has been on [Ubuntu 19.04](http://releases.ubuntu.com/19.04/) running on a [Virtual Machine (VM)](https://en.wikipedia.org/wiki/Virtual_machine).

**\*** It is **highly recommended** to use a Linux-based operating system. Development with ReactJS, Node, and JavaScript on a non-linux distributed OS may lead to dependency issues.  

## Table of Contents  
Key: "**\***" = (optional, but recommended)  
1. **Getting Started**  
   a. [Setting up Linux OS on Virtual Machine](https://github.com/KSU-CS-Software-Engineering/HSPC/wiki/Setting-up-a-VM-&-Linux-OS).  
   b. [Installing Git](https://github.com/KSU-CS-Software-Engineering/HSPC/wiki/Installing-Git).   
   c. [Installing NodeJS & NPM](https://github.com/KSU-CS-Software-Engineering/HSPC/wiki/Installing-NodeJS-&-NPM).   
   d. Cloning the Repository.  
   e. [Installing Docker](https://github.com/KSU-CS-Software-Engineering/HSPC/wiki/Installing-Docker).  
   f. [Installing MSSQL Container](https://github.com/KSU-CS-Software-Engineering/HSPC/wiki/Installing-MSSQL-Container).   
   g. [Installing DBeaver](https://computingforgeeks.com/install-dbeaver-on-ubuntu-18-04-ubuntu-16-04-debian-9/).  
   h. [Connecting to MSSQL](https://github.com/KSU-CS-Software-Engineering/HSPC/wiki/Connecting-to-MSSQL).  
   j. [Setting up the database](https://github.com/KSU-CS-Software-Engineering/HSPC/wiki/Setting-Up-The-Database).  
   i. **\*** [Install VS Code](https://code.visualstudio.com/download).  
2. **Known Bugs**  
   a. [SQL Injection vulnerability upon account registration](https://github.com/KSU-CS-Software-Engineering/HSPC/wiki/SQL-Injection-Vulnerability).  
   b. [Blank Scorecard at Upload](https://github.com/KSU-CS-Software-Engineering/HSPC/wiki/Blank-Scorecard-at-Upload).  
   c. [Empty Event Creation](https://github.com/KSU-CS-Software-Engineering/HSPC/wiki/Empty-Event-Creation).  
   d. [Past Event Creation](https://github.com/KSU-CS-Software-Engineering/HSPC/wiki/Past-Event-Creation).  
   e. [Conflicting Events](https://github.com/KSU-CS-Software-Engineering/HSPC/wiki/Conflicting-Events).  
   f. [Blank Team Creation](https://github.com/KSU-CS-Software-Engineering/HSPC/wiki/Empty-Team-Creation).  
3. **Common Issues and Fixes**  
   a. [ELIFECYCLE upon NPM Start](https://github.com/KSU-CS-Software-Engineering/HSPC/wiki/ELIFECYCLE-upon-NPM-Start).  
4. **Back-Log**  
   a. [Back-Log](https://github.com/KSU-CS-Software-Engineering/HSPC/wiki/Work-Items).  
 
    
