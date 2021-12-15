Welcome to the com.castsoftware.labs.owasp.java.html.sanitizer wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RNs)

<a name="introduction"></a>
# Introduction 
This extension provides a blackbox file defining additional `sanitization methods` for the library `OWASP Java HTML Sanitizer`.  


<a name="situation"></a>
# In what situation should you install this extension?
When you **use AIP 8.3.29 or below**, and your JEE application write pages to the web, and you want to enable User input check Data flow analyzer with accurate results for the rule **Avoid cross-site scripting (persistent)**.   
For **AIP 8.3.30 and above**, this extension is **not required**, as the definition is now integrated in the standard configuration.  
See last row in table of AIP SP 30 RNs at: [RNs 8.3.30](https://doc.castsoftware.com/display/AIPCORE/8.3#8330)  


How can one notice such a configuration is required ?
* In the Dashboard, at the end of the analysis      
When a violation for the rule **Avoid cross-site scripting (persistent)** shows a flow stack comprising call to OWASP Java sanitizer method to neutralize the tainted input.        

* In the SecurityAnalyzer log     
For instance, the log could OWASP Java HTML Sanitizer methods used by the application, but not defined.     
The section to look for is starting with the message:    

2019-05-16 12:15:20,442 INFO  SecurityAnalyzer.BlackboxDynamic BlackboxInputsAndTargets **Method without neither implementation nor definition:**


 
<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with **all AIP versions from 8.3.3** till 8.3.29.  
It should not be used with AIP 8.3.30, and above.    

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 and CSS3 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="Configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:     
**SecurityAnalyzer.log**     
1) Check that the custom blackbox named **`QR8410-OWASP_Java_HTML_Sanitizer_1.0.0`** (version will vary) has been loaded correctly as follow:              

2020-05-23 02:29:49,611 INFO  CastIL.Application AddBlackbox **Adding blackbox** C:\ProgramData\CAST\CAST\Extensions\com.castsoftware.labs.owasp.java.html.sanitizer.1.0.0\configuration\blackboxes\QR8410-OWASP_Java_HTML_Sanitizer.blackbox.xml    
2020-05-23 02:29:49,613 INFO  CastIL.Blackboxes.BlackBoxHelper Validate **Validating QR8410-OWASP_Java_HTML_Sanitizer_1.0.0**

No other message is displayed when DataflowRunner loads such blackbox file defining sanitization methods.     


<a name="expect"></a>
# What results can you expect?

For JEE applications using OWASP Java Html Sanitizer, the result will be accurate results.

<a name="rules"></a>
## List of quality rules

none


<a name="KnownIssues"></a>
# Known issues

- none

<a name="Limitations"></a>
# Limitations and potential enhancements

- methods using generics parameter are not yet defined.    

<a name="RNs"></a>
## Release Notes

## Version 1.0.0 Release Notes
* Initial publication
* Defines as sanitization **1 method** of **1 classes**

## Version 1.1.0 Release Notes
* Added 2 blackbox files for QRs 8408 and 84820, in addition to the former 8410, because we have 3 XSS rules (reflected (non persistent) , persistent, and through API requests)   
* still this definition is valid from AIP 8.3.16 (notation QRXXXX-), and required till 8.3.29 included.    