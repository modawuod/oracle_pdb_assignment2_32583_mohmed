# oracle_pdb_assignment2_32583_mohmed
# Assignment II: Oracle Pluggable Database (PDB) Administration

## 1. Assignment Overview
This assignment demonstrates the practical implementation of Oracle Multitenant Architecture, focusing on creating, managing, and configuring Pluggable Databases (PDBs) and managing database users.

## 2. Oracle Environment
- **Oracle Version:** Oracle Database 21c Express Edition (XE)
- **Operating System:** Windows
- **Tools Used:** SQL*Plus CLI, Oracle Enterprise Manager (OEM) Express

## 3. Task Documentation
- **PDB Creation:** Successfully configured and verified the permanent PDB named `mo_pdb_32583`.
- **User Creation:** Created the database user `mohmed_plsqlauca_32583` inside the PDB and granted CONNECT, RESOURCE, and DBA privileges.
- **Temporary PDB:** Created `mo_to_delete_pdb_32583` to test multitenant lifecycle management and successfully dropped it including datafiles.
- **OEM Management:** Successfully authenticated and accessed the OEM Database Express Dashboard to monitor PDB status.

## 4. Challenges and Solutions
- *Challenge 1:* Encountered error `ORA-65005` due to invalid path syntax during PDB creation.
- *Solution:* Solved by specifying the full Windows destination path using `CREATE_FILE_DEST`.
- *Challenge 2:* Received "Invalid Database Credentials" when attempting to log in to OEM Express as SYS.
- *Solution:* Resolved by passing the explicit administration role via connection syntax and ensuring container synchronization.

## 5. Lessons Learned
Gained hands-on technical skills in Oracle Multitenant architecture administration, container/pluggable session switching, user authorization management inside specific PDB containers, and clean lifecycle database disposal.

## 6. Integrity Statement
I confirm that this assignment represents my own practical work, screenshots, and documentation. All external resources consulted have been properly acknowledged.
