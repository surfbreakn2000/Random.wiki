#############################################################################################################
## This parameter file is used by the Antigen landing, staging and reporting tables load and Antigen load
##
## CHANGE HISTORY
##
## Date        Author     		JIRA      		  	Description
## ----------  ---------  		----------  	  	-----------------------------------
## 01/25/2021  Ben Tackett	    JIRA Epic/Section 	Easy to understand description
##
#############################################################################################################
## Global Parameters
[Global]

## Workflow, Worklet, or Session Parameters
[folder name.WF:workflow name]
$DBConnection_Source=whatever you want here
$DBConnection_Target=whatever you want here
$$WF_EMAIL_SUBJECT=whatever you want here
$$WF_TGT_FOLDER=whatever you want here
$$WF_SRC_FOLDER=whatever you want here
$$WF_SCRIPT_FOLDER=whatever you want here
$$P_ETL_USER=whatever you want here

#############################################################################################################
[folder name.WF:workflow name]

#############################################################################################################
[folder name.WF:workflow name]

#############################################################################################################


## Syntax Helpers ###########################################################################################
## Workflow, Worklet, or Session Parameter identifier syntax ################################################
## [Global]
## [Service:service name]
## [Service:servic name.ND:node name]
## [folder name.WF:workflow name]
## [folder name.WF:workflow name.WT:worklet name]
## [folder name.WF:workflow name.WT:worklet name.WT:worklet name...]
## [folder name.WF:workflow name.ST:session name]
## or
## [folder name.WF:workflow name.WT:worklet name.ST:session name]
## or
## [folder name.session name]
## or
## [session name]

## Parameter names that can be used #########################################################################
## $$DATAMART_SCHEMA
## $$DBOwner_Datamart
## $$DBOwner_Landing
## $$DBOwner_Staging
## $$LOGIN_USER
## $$POST_STATS
## $$SRC_FILE_NM
## $$SRC_LOCAL_FOLDER
## $$SRC_NM
## $$TARGET_TBL_NM
## $$TGT_FTP_FILE_PATH
## $$TRUNC_TBL1
## $$WF_ARCH_FOLDER
## $$WF_EMAIL_DLIST
## $$WF_FILE_PATTERN
## $$WF_FTP_FILE_PATH
## $$WF_HOUR_HH
## $$WF_MINUTES_MM
## $$WF_TGT_LOCAL_INFA_FILE_PATH
## $$PRE_SQL=call sysadm.ebi_utility_pack.truncate_tbl_proc('EBI_LANDING','LN_SF_VMS_HEALTHCLOUDGA__EHRIMMUNIZATION__C');
## $$POST_SQL=call sysadm.ebi_utility_pack.gather_tbl_stats_proc('EBI_LANDING','LN_SF_VMS_HEALTHCLOUDGA__EHRIMMUNIZATION__C');
## ***For SQL do NOT include the semicolon at the end. Informatica will read it, try it, and then error out.
