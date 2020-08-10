Visualforce page that displays account information of currently logged  in user. Utilizes [AccountDisplayController](https://github.com/EX-Salesforce-Training/project-1-team-uh/wiki/AccountDisplayController).

Click [here](https://github.com/EX-Salesforce-Training/project-1-team-uh/blob/master/Project%201/force-app/main/default/pages/AccountDisplay.page) to view the code.

## IF `acc` is null
If the `acc` variable in the controller is null, display a message that says, 'There are no accounts associated with your profile.'
## `acc` not null
Otherwise, use the information found in `acc`. We do that by setting the value inside a pageBlockTable to `acc`. Within the scope of a pageBlockTable, we refer to it as `ac`. We've created a pageBlockTable for each field of `ac`, for readability.
## commandButton
When pressed, calls on the `action` method inside the AccountDisplayController, which updates the information on the account fields.