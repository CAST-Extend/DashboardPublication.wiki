Welcome to the com.castsoftware.uc.MissingLinkTransaction wiki!

Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)  
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
- [How to use Bat File](#Bat)  
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RN)
- [Version](#VR)

## **Introduction**

This extension has 2 queries which gathers important data related to transaction flows and this saves lot of time for AIAs who are investigating Transaction correctness.
* Query 1 :  List Transactions reaching Data functions
* Query 2 :  Missing link Help query
* Query 3 :  Coverage by Artifact Type


<a name="situation"></a>
##  In what situation should you install this extension?
If your environment is based on dashoboards being published in a different server, than this extension will help you to publish your changes from your DEV to PROD

<a name="AIPcompatibility"></a>
## CAST AIP compatibility

This extension is tested on 8.3.5

<a name="SupportedDBMS"></a>
## Supported DBMS servers
This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |   

 
<a name="Configuration"></a>
## Configuration instructions
Extension should be downloaded and installed as per standard documentation mentioned here :
https://doc.castsoftware.com/display/EXTEND/Extending+CAST+AIP

<a name="Operation"></a>
## Operation instructions
**Source preparation and analysis configuration instructions**

FP supported license key to be used

Recommended to thoroughly validate DLMs to avoid unwanted links

<a name="Analysis"></a>
### Analysis processing
The extension will generate an Excel report with data containing output of these 2 queries in 2 separate sheets


<a name="Checks"></a>
###  Checks to be performed upon analysis
The output will be shown in "Execute" tab of CMS in "Reports and Logs" section with  a link to open the report directly along with the path information.

<a name="expect"></a>
## What results can you expect?
* * Backup Local/Central/Mngt Schema from DEV Server
* * Backup Local/Central/Mngt Schema from PROD Server
* * Delete Local/Central/Mngt from PROD Server
* * Restore Local/Central/Mngt to PROD Server with the backup taken from DEV
* * Consolidate AAD on PROD Server
* * Reload AAD cache
* * Reload AED cache
* * Refresh of AAD Tags from csv called “common-categories” found the same foldermight work for you
* * Comparison of metrics in both environments (DEV and PROD)
* * Refresh the components and violations

## Known issues
* none reported. Please report the issues to tooling team

<a name="Limitations"></a>
## Limitations and potential enhancements
add any if known enhancement

<a name="VR"></a>
## Versions
Version 1.0.2 Added Bat tool file 

<a name="RN"></a>
##  Release Notes
Version 1.0.3 Updated Report name 