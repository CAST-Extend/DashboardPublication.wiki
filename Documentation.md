Welcome to the DashboardPublication wiki!

Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production. The extension is published under GNU LGPL v3 open source license

Table of content
Introduction
In what situation should you install this extension?
CAST AIP versions compatibility
Supported DBMS servers
Configuration instructions
Operation instructions
Analysis processing
Checks to be performed upon analysis
What results can you expect?
How to use Bat File
Known issues
Limitations and potential enhancements
Release Notes
Version
Introduction
This Reports provides the list of artifacts that are analyzed in local base, and not part of any modules(Central).


CAST AIP compatibility
This extension is tested on 8.3.6


Supported DBMS servers
This extension is compatible with the following DBMS servers (hosting the Analysis Service):

CAST AIP release	CSS	Oracle	Microsoft
All supported releases	Supported		

Configuration instructions
Extension should be downloaded and installed as per standard documentation mentioned here : https://doc.castsoftware.com/display/EXTEND/Extending+CAST+AIP


Operation instructions
Source preparation and analysis configuration instructions FP supported license key to be used


Analysis processing
The extension will work after snapshot level (after all analyzers)


Checks to be performed upon analysis
Installing the extension on your schema was run this report and the executioner report will be available in the reports section of the AIP.


What results can you expect?
The Below actions are run in sequence so the publication process can be automated.

1.	Backup Local/Central/Mngt Schema from DEV Server
2.	Backup Local/Central/Mngt Schema from PROD Server
3.	Delete Local/Central/Mngt from PROD Server
4.	Restore Local/Central/Mngt to PROD Server with the backup taken from DEV
5.	Consolidate AAD on PROD Server
6.	Reload AAD cache
7.	Reload AED cache
8.	Refresh of AAD Tags from csv called “common-categories” found the same foldermight work for you
9.      Comparison of metrics in both environments (DEV and PROD)
10.     Refresh the components and violations


Known issues
none reported. Please report the issues to tooling team

Limitations and potential enhancements
add any if known enhancement

Versions
Version 1.0.0


Release Notes
Version 1.0.0