Controller for [AccountDisplay visual force page](https://github.com/EX-Salesforce-Training/project-1-team-uh/wiki/AccountDisplay-Page).

Click [here](https://github.com/EX-Salesforce-Training/project-1-team-uh/blob/master/Project%201/force-app/main/default/classes/AccountDisplayController.cls) to see the code.

## Getting Current User ID 
In order to query for data specific to current user, the id of the current user is needed. We call on the session and locate the id, assigning it to the `userId` variable.

## Getting Account information

Upon creation of a customer login, a related account and contact are created. We need to display Account information on the page. In order to query for the Account, we need the Contact ID. So, we query for the Contact ID using the user ID, then query for the Account information using the Contact ID, and assign it to the `acc` variable.

## Error handling

That querying takes place inside a try block, so in the case of an error (such as a contact or account not being found), we set the `acc` to null. In the AccountDisplay visual force page, different information is displayed depending on whether `acc` is null or not. See the wiki page for the [AccountDisplay visual force page](https://github.com/EX-Salesforce-Training/project-1-team-uh/wiki/AccountDisplay-Page) for more information.