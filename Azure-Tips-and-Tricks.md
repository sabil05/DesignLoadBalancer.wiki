# Welcome to the Tips and Tricks wiki!

# **Tips for keeping your Azure Subscription clean.** 

We can clean up the Azure resources with in the subscription which are not in used. In order to achieve this we have to do the following perquisites. 

While creating a resources in Azure Resource Group, we should create a tag called **> expireOn > ** with **date (YYYY-MM-DD) **value.
1. Create a resources with the tag **> expireOn > ** with **date (YYYY-MM-DD) **
1. Create an Automation Account with RunAsAccount enable. 
1. Import three modules in automation account. Home > Automtation Account > Module > Browse gallary. Import the following 3 modules. 
     * az.account
     * az.resourcegraph
     * az.resources
1. Import the powershell in your Runbook section and create a scheuler for the same. 
      
When we have a above mentioned tag created, we will have a powershell script which will be scheduled to check whether the tags value is earlier than today then the script go ahead and delete/remove the resources. The condition will be checked on the basis of Resource graph. 


I hope this is helpful article. 

Thank you.
