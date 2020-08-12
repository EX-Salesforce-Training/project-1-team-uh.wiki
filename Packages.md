Click [here](https://github.com/EX-Salesforce-Training/project-1-team-uh/blob/master/Project%201/force-app/main/default/pages/Packages.page) to see the code.

Visual force page calling on [MailPackageController](https://github.com/EX-Salesforce-Training/project-1-team-uh/wiki/MailPackageController). 

## IF Inhabitants OR userMails is NOT null
If the queries for inhabitants AND userMails return the desired list, iterate through the userMails in an apex:pageBlock, calling on an individual mail record by the variable `mail`. Display all `mail` fields in a seperate apex:column. 

## IF Inhabitants OR userMails is null
Inside the MailPackageController, there is a query for Inhabitants and userMails. If either dont return anything, display the error message. 

