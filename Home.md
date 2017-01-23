Welcome to the Natural-Adabas-Extension-Description-Page wiki!

>Target audience: This document is to be used in the use of Extension made available by the Community of CAST Users "Natural Adabas Extension" by IT professionals experienced in operating CAST AIP platform for Application analysis (for AI Admins that need to analyze applications which use BIRT Report Files).

***

>Warning: Extension described in this document is delivered as-is. This Extension is made available by CAST User Community. This Extension is governed by Open Source License. Please consider all necessary steps to validate and to test this Extension in your environment before using it in production.

# 1. Description
This extension analyzes Natural-Adabas technology. The Extension should be used in the following situation:
This extension should be able to analyze a Natural - Adabas application, and provide a framework to deliver maintainability and quality indexes.

## 1.1 Version
 
* Version: 3.0
* Date: September 2016
* Key notes: Current version

## 1.2 Use cases
 
* Technology: Natural-Adabas
* Techno type
* KD: Yes
* FP count: Yes
* Sizing: Yes
* Quality: Yes

# 2. Compatibility

## 2.1 CAST AIP Compatibility
The following table gives list of CAST AIP configuration where Extension has been implemented:

|CAST AIP Release   | Has previously worked |  In version of Extension |
| ------------- | ----------------- |  ------------------ | -------------   |
| 7.3.x Where X>=7.3.6  | Yes   | Current version (V3.0)   |
| 8.x   | Yes   | Current version (V3.0)   |
| Quality Rules   | Yes   | Current version (V3.0)   |

## 2.2 Other Technology Compatibility
No additional information is available
 
## 2.3 Recent Implementation

|Date   | CAST Version |  Extension Version | Key Notes   |
| ------------- | ----------------- |  ------------------ | -------------   |
| December 2006   |    | V1.0   | Dexia BIL    |
| September 2008   | V6.x   | V2.0   | Dexia BIL    |
| December 2008    | V6.x   | V2.0.3   | GEHIS (JMH - pilot), NESSPRO ESPANA  (Call 17668)   |
| January 2010   | V6.3 Oracle only   | V2.0.6   | NTT DATA ITALIA SPA / VALUE TEAM, GEHIS (JMH, ATA - pilot), Ibermática / ONCE   |
| June 2013   | V7.0.x, x >= 11, Oracle + CSS   | V2.1.0   | Capgemini, Servicio Público de Empleo Estatal (SEPE)   |
| July 2013   | V7.0.x, x >= 11, Oracle + CSS   | V2.1.1   | Canal de Isabel II, Capgemini, ATOS for FNAC, Steria for SNCB (NBI, june 2014) 5 MLoC, 17,684 files   |
| September 2016   | V7.3.x, 8.x   | V3.0   | Current version   |

# 3. Prerequisites and Installation

# 3.1 Prerequisites
The following table gives the complete list of technical prerequisites to be met before installing the Extension: 
* An installation of any compatible release of CAST AIP (see table above)

## 3.2. Installation Instructions
* Download the extension from CAST Extension Downloader
  * The CAST Extension Downloader is provided along with the CAST Installation
* Install with CAST Server Manager
  * Installing an extension with new CAST Schemas
    * Launch CAST Server Manager from windows start menu and connect to the CAST Storage Service or commercial RDBMS that   is hosting your existing CAST schemas.
    * Click Schema Installation or Database Installation on the toolbar
    * Select either Application Analytics platform installation or Additional Analysis platform as per your requirements, then click Next.
    * If you have downloaded any extensions with the CAST Extension Downloader (i.e. you have extensions located in %PROGRAMDATA%\CAST\CAST\Extensions), you will see Select Extension to Install view
    * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
    * Once extension is selected for installation, click the Next button to continue.
    * The CAST schema installation options will now be displayed.
    * Click to Proceed to start the installation.
    * On completion of the CAST schema installation process, your chosen extensions will also have been installed
* Installing an extension with existing CAST schemas
  * Launch CAST Server Manager from the Windows Start menu and connect to the CAST Storage Service or commercial RDBMS that is hosting your existing CAST schemas.
  * Existing CAST schemas are listed in the CAST Server Manager window - if they have been installed as a "combined" installation (i.e. all at the same time) then they will be grouped together. Schemas that have been installed separately, will be listed separately.
  * You must install the extensions to all the schemas used by your target Application
Simply right click the "combined group" schema and then select Manage Extensions, you will see Select Extension to Install view
  * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
  * Once extension is selected for installation, click the Next button to continue
  * The CAST schema installation options will now be displayed
  * Click to Proceed to start the installation
  * On completion of the CAST schema installation process, your chosen extensions will also have been installed

# 4. How to Use

## 4.1 Features and Environment
* if your application contains Natural Adabas source code and you want to view these object types and their links with other objects then use this extension
* This Extension will analyze Natural Adabas objects and the links between them
* you can create a user defined universal analyzer job 

## 4.2 Analysis Strategy
Nothing specific

## 4.3 Extension of Technology Coverage, with UA/UI
In case of UA/UI, the Extension is extending technology coverage for CAST operations. The specifics below indicate how to operate such Extension.

### Packaging and delivering source code of specific technology
The following points indicate how to extract source code, give instructions for source code delivery, all elements that are to be given to a technology Subject Matter Expert who has access and authorizations to source code repositories:

Important to mention here is the Adabas files needed are to be provided using a Natural mainframe specific technology called SYSTRANS tool. Check the extensions in the metamodel to see how these different source types are to be provided, or check the table below.

| Source type   | Required Extension | Comments |
| ------------- | ----------------- |  ------------------ |
| Natural Programs   | *.NSP   |
| Natural Batch Programs   | *.NSB   |
| Natural Sub Programs   | *.NSN   |
| Natural Local Data Area   | *.NSL   |
| Natural Global Data Area   | *.NSG   |
| Natural Parameter Data Area   | *.NSA   |
| Natural Maps   | *.NSM   |
| Natural Copy Source   | *.NSC   |
| Natural Help Routines   | *.NSH   |
| Natural External Subroutines   | *.NSS   |
| Natural DDM (Data Definition Module)   | *.NSD   | This is the logical file definition.
 See Software AG guide on how to Generate DDM from an SQL Table :http://documentation.softwareag.com/natural/nat426mf2/dbms/nsq-ddm.htm#nsq-ddm-sqlserv-gen   |
| Adabas Files (Mainframe only)   | *.adabas   | In case of Adabas, the physical file definition resides on Adabas FDT, a logical definition i.e. DDM can be created and maintained through PREDICT (data dictionary). On Mainframe, Adabas files must be extracted using the following procedure: The unload of PREDICT data is done with these commands ://CMSYNIN DD *  SYSDIC   MENU   CHILD FILE ALL   FIN   /*   |

### Pre-processors for UAs/UIs
In case of the presence of a pre-processor for the UA/UI, please provide details on how to use:
* Go To  Preprocessor folder
* Copy files inside input (location of files to be processed) folder
* Double click on launch.bat, batch file and look for correct execution in Windows Console
* Pre-processed files will be generated in Output folder. Check for output results, it mainly consists of object definitions
* Copy the entire Output folder to Source folder for Packaging

The ‘go.bat’ file contains some parameters that are listed below:

| Parameter   | Description   | Comment |
| ------------- | ----------------- |  ------------------ |
| Input directory   | Location of files to be processed   | Suggested to   leave as is and put the to be processed files here   |
| Output directory   | Location of   processed files   | Suggested to leave as is and copy/paste the processed file to the Cast source code directory   |
| Report file   | Name of the report file   | Always located in the pre-processor directory. One can change the name of the report   |
| Source code type   | Type of source code to be processed   | Can be either ADABAS or NATURAL   |
| Source code   origin    | Origin of source code; potential values can be MAINFRAME, WINDOWS or UNIX   | To describe   where the source code originates from   |

### Analyzing source code of specific technology
No additional information is available

## 4.4 Documentation History
No additional information is available

# 5. What results can be expected
Once the analysis/snapshot generation has completed. The following objects, links will be available in CAST Enlighten/TCC.

## 5.1 Outputs
Once the analysis/snapshot generation has completed, you can view the results in the normal manner. After analysis, you should get the list of all object types in module section. The following objects will be displayed in CAST Enlighten.

* AdabasFile
* AdabasFileNumber
* AdabasView
* DataSection
* NaturalAliasView
* NaturalAliasViewDA
* NaturalBatchProgram
* NaturalCopyBook
* NaturalExternalSubroutine
* NaturalGlobalDataArea
* NaturalHelperSubroutine
* NaturalLocalDataArea
* NaturalMap
* NaturalParameterDataArea
* NaturalProgram
* NaturalProject
* NaturalSubProgram
* NaturalSubroutine
* NaturalView
 
This translates to the following in CAST Enlighten:

## 5.3 Links
Information currently Unavailable

## 5.4 Quality Rules


