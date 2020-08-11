Click [here](https://github.com/EX-Salesforce-Training/project-1-team-uh/blob/master/Project%201/force-app/main/default/classes/MailPackageController.cls) to see the code.

Controller used for the [Packages](https://github.com/EX-Salesforce-Training/project-1-team-uh/blob/master/Project%201/force-app/main/default/pages/Packages.page) visual force page.

## Get current user ID
We need to get all mail of the currently logged in user. First we need the user id. We do that by calling on the current session, and assigning the value of 'UserId' to the variable 'userID'.

## Getting Inhabitants
In order to get the mails of the current user, we must get the Inhabitants of the current user.
Mails belong to an Inhabitant, which belongs to a Contact, which belongs to a User. Being that we have the userID, we simply work in reverse.
We query for a the contactID from the user using the `userID` variable, then query for a contact record with `u.contactID` (from the previous query)