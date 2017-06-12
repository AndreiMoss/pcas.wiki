





System Administration Guide – PCAS Guide

Project Manager: Cameron Hunt

Team Members: Andrei Moss, Andrew Saporito, Austin Park, Marlena Hochmuth, Savannah Wheeler

ORIGINAL PLAN DATE: 6/7/2017

REVISION DATE:

REVISION:





Table of Contents (needs updated at end)

About this Document -System Administration Manual	2

Revision History	5

Introduction	6

Introduction and Purpose	6

Project References	6

Glossary	6

SYSTEM OVERVIEW	6

System Application	6

System Organization	6

Information Inventory	6

Resource Inventory	6

Report Inventory	7

Processing Overview	7

Communications Overview	7

Security	7

SITE PROFILE(S)	7

Site Location(s)	7

Primary Site	7

SYSTEMS ADMINISTRATION	7

User and Group Accounts	7

Adding/Deleting Users	8

Setting User Permissions	8

Adding/Deleting User Groups	8

Setting User Roles/Responsibilities	8

Server Administration	8

Creating Directories	8

Building Drive Mappings	8

System Backup Procedures	8

Maintenance Schedule (Daily, Weekly)	8

Off-Site Storage Procedures	8

Maintaining Backup Log	9

Printer Support	9

Maintenance	9

PRINT JOBS	9

System Maintenance	9

Monitoring Performance and System Activity	9

Installing Programs and Operating System Updates	9

Maintaining Audit Records of System Operation	9

Maintenance Reports	9

Security Procedures	9

Issuing IDs and Passwords	10

License Agreements	10

Network Maintenance	10

LAN Design	10

Communications Equipment	10

Inventory Management	10

Maintaining Hardware and Software Configurations	10

Maintaining Floor Plans	10

Installing Software/Hardware (New, Upgrades)	10

Maintaining Lists of Serial Numbers	10

Maintain Property Inventory	11

Training Backup Administrator	11

End-User Support - Procedures for Support and Contract Information	11

Escalation Procedures	11

Documentation	11

Troubleshooting Issues	11

Database Maintenance	11

Database User/Group Access	11

Adding/Deleting Users to Database	11

Setting User Permissions for Database	11

Adding/Deleting Groups for Database	12

Re-indexing Database	12

Packing/Compressing Database	12

Data Entry/Modification/ Deletion	12

Database Reporting	12

Database Backup and Restore	12

Application Maintenance	12

Application User/Group Access	12

Adding/Deleting Application users	12

Setting User Application Permissions	12

Adding/Deleting Application Groups	12

Procedures to Start and Stop the Application	13

Application Flow Chart	13

Description of Major Program or Sub-program Modules	13


 
REVISION HISTORY

REVISION NUMBER	DATE	COMMENT

1.0	June 7, 2017	Document Started
		
		
		

 
INTRODUCTION

A System Administration Manual serves the purpose of an Operations Manual in distributed (client/server) applications.

          INTRODUCTION AND PURPOSE

This section introduces and describes the purpose of the Systems Administration Manual, the name of the system to which it applies, and the type of computer operation

PROJECT REFERENCES

Server User Guide:
https://www.supermicro.com/support/resources/results.cfm

JBOD User Guide:
https://www.supermicro.com/manuals/chassis/4U/SC847_JBOD.pdf

CentOS 7:

GLOSSARY

This section lists all definitions or terms unique to this document or computer operation and subject to interpretation by the user of this document.

SYSTEM OVERVIEW

SYSTEM APPLICATION

This section provides a brief description of the system, including its purpose and uses.

HARDWARE INVENTORY

SYSTEM ORGANIZATION / ARCHITECTURE DIAGRAM 

This section describes the organization of the system using a chart depicting components and their interrelationships.

SECURITY

This section describes the security considerations associated with the system.

SSH Router FW ?

SYSTEMS ADMINISTRATION

This section introduces the responsibilities of the System Administrator, as discussed in the subsequent sections.

USER AND GROUP ACCOUNTS

This section introduces topics related to system users.

ADDING/DELETING USERS

This section describes procedures to create/delete user logins and password accounts.

SETTING USER PERMISSIONS

This section describes procedures to give users/restrict access to certain files.

ADDING/DELETING USER GROUPS

This section contains procedures to create/delete user groups.

SETTING USER ROLES/RESPONSIBILITIES

This section describes the roles that are granted to each group or individual user(s).

SERVER ADMINISTRATION

This section describes procedures to setup servers, including naming conventions and standards.

CREATING DIRECTORIES

This section describes procedures to create server directories, and a complete description of the existing directories.

BUILDING DRIVE MAPPINGS

This section describes procedures to create server drive mappings, and a complete description of the existing drive mappings.

SYSTEM BACKUP PROCEDURES

This section describes procedures for regularly scheduled backups of the entire network, including program and data storage, and the creation and storage of backup logs.

MAINTENANCE SCHEDULE (DAILY, WEEKLY)

This section describes documented daily and weekly backup schedules and procedures. The procedures should include tape labeling, tracking, and rotation instructions.

MAINTAINING BACKUP LOG

This section describes procedures for creating and maintaining backup logs.

SYSTEM MAINTENANCE

This section discusses procedures for maintaining the file system.

MONITORING PERFORMANCE AND SYSTEM ACTIVITY

This section contains procedures to monitor system usage, performance, and activity.  This may include descriptions of system monitoring tools, the hours of peak demand, a list of system maintenance schedules, etc

INSTALLING PROGRAMS AND OPERATING SYSTEM UPDATES

This section includes procedures on how to install and test operating system updates.  Once tested, instructions are to be provided to move/install the operating system updates to the operational environment

MAINTAINING AUDIT RECORDS OF SYSTEM OPERATION

This section describes procedures for the setup and monitoring of the operating system and application audit trails.

MAINTENANCE REPORTS

This section includes procedures to create and update maintenance reports.

NETWORK MAINTENANCE

This section describes procedures to maintain and monitor the data communications network.

LAN DESIGN / DATA FLOW DIAGRAM

This section contains a layout of the network.

INVENTORY MANAGEMENT

This section contains a complete hardware and software inventory to include make, model, version numbers, and serial numbers.

MAINTAINING HARDWARE AND SOFTWARE CONFIGURATIONS

This section describes procedures for maintaining the configuration information for the hardware and software installed.

INSTALLING SOFTWARE/HARDWARE (NEW, UPGRADES)

This section describes procedures for installing new or upgrading hardware and software.

MAINTAINING LISTS OF SERIAL NUMBERS

This section describes procedures for maintaining all serial number lists required at the site.

MAINTAIN PROPERTY INVENTORY

This section describes procedures for maintaining a property inventory at the site.

DOCUMENTATION

This section describes the documentation required of System Administrators as they perform system administration.

TROUBLESHOOTING ISSUES

This section describes how to conduct and document troubleshooting activities.

DOCKER INSTALLATION

This section describes how to conduct and document troubleshooting activities.

OPENSHIFT INSTALLATION

This section describes how to conduct and document troubleshooting activities.

APACHE SPOT INSTALLATION

This section describes how to conduct and document troubleshooting activities.

MOLOCH INSTALLATION

This section describes how to conduct and document troubleshooting activities.

APPLICATION MAINTENANCE

APPLICATION USER/GROUP ACCESS

Describe who provides application access and the procedures for granting access.

ADDING/DELETING APPLICATION USERS

Provide the responsible person who adds and deletes users to the application.  Include the procedures for adding/deleting users.

SETTING USER APPLICATION PERMISSIONS

Provide the responsible person who sets the permissions for users of the application.

ADDING/DELETING APPLICATION GROUPS

Provide the procedures and responsible person for adding/deleting application groups.

PROCEDURES TO START AND STOP THE APPLICATION

Provide who has responsibility to start and stop the application.  Include a rationale for stopping the application, and the steps to take to restart after identified problems are corrected.

APPLICATION FLOW CHART

Provide a flow chart depicting how the information moves from the application to the database.

DESCRIPTION OF MAJOR PROGRAM OR SUB-PROGRAM MODULES

Describe the processes within the application or module.  If more than one module is operating for this system, describe each module.
