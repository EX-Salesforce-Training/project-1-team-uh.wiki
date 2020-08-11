Click [here](https://github.com/EX-Salesforce-Training/project-1-team-uh/blob/master/Project%201/force-app/main/default/classes/MailPackageController.cls) to see the code.

Controller used for the [Packages](https://github.com/EX-Salesforce-Training/project-1-team-uh/blob/master/Project%201/force-app/main/default/pages/Packages.page) visual force page.

## The Plan
We need to get all Mail__c of the currently logged in user.
Mail__c belong to an Inhabitant__c, which belongs to a Contact, which belongs to a User.
Contacts can have multiple Inhabitants. Inhabitants can have multiple Mails.
In order to get the Mails of the current user, we must get all the Inhabitant__c of the current user.
Being that we have the userID, we simply work in reverse.

## Get current user ID
First we need the user id. `Auth.SessionManagement.getCurrentSession()` returns a map with information on the current session. We assign that to the `session` variable,  assigning the value of 'UserId' to the variable `userID`.

## Getting Inhabitants
We query for a the contactID from the user using the `userID` variable, then query for a Contact record with `u.contactID` (from the previous query). We store that Contact record inside a variable called `contact`.
We initialize a list of Inhabitant__c named `inhabitants`, as well as a list of Mail__c called `userMails`.
Inside a for loop, we query for all Inhabitant__c id's that looks-up to a Contact with the id of the `contact` that we have previously queried for.

All of that logic goes inside a try block so that in the event of a user not having one of the queries, we are able to return an error message. (See the first catch block).

## Getting Mails
We loop through all the inhabitants of the signed in user through the `inhabitants` list that we queried for previously. For each inhabitant, we query for their Mail__c, then push it into the list `userMails`. All of these inhabitants belong to the same user, so different inhabitant's mails will belong to the same user.

This logic is done a try block so that in the case of a user not having any mails, we can output a message (see the following catch block).




