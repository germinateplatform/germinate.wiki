# Germinate Gatekeeper
We already explained how to set up the initial Gatekeeper Administrator account in Section [[Setup]]. This user is a Gatekeeper administrator, but does not have access permissions to any of your Germinate instances by default. Check Section ["Grant permissions"](#grant-permissions) to see how you can grant permissions to each user.

## Adding a new Germinate instance
Gatekeeper can act as the authentication mechanism for as many Germinate instances as you like. By sharing the same Gatekeeper  between multiple Germinate instances, you can reuse user accounts between instances.

Each time you want to add another Germinate instance that uses authentication to your system, you need to add it to Gatekeeper as well. By doing so, Gatekeeper knows about the Germinate instance and you can define which users should have access to the data.

[[images/gatekeeper-database-systems.png]]

The figure above shows the interface that is used to define new Germinate instances. Each entry in the top table represents a Germinate database. Please note, that user access is based on the database, not the web-frontend and that it is indeed possible to have multiple web interfaces point at the same database. To define a new instance, fill in the text fields below the table and click on the "Add" button. The new instance will appear at the bottom of the table.

## Adding a new user

[[images/gatekeeper-add-user.png]]

To add a new user to the system, select "Add new user" in the main menu. The figure above shows the interface that is used to add a new user. Fill in all the fields to create a new user. The user will automatically get limited access to Gatekeeper which allows them to change their email address and password easily.

## Granting permissions<a name="grant-permissions"></a>
There are two ways to grant permissions for a user to access a specific instance of Germinate. The first method involves selecting the user from the user list and then using the "Grant permission" section to add permissions to an existing Germinate instance or to grant permissions for a new instance.

For the second method, select the "View database system list" item in the main menu. Then select the system you want to add a user to. On the next page, use the form below the table to select the user and the user type to grant the new permission.

## Handling user registration requests
If a Germinate instance allows users to register a new account, and this account needs to be approved before it can be used, an email will be sent to the main Gatekeeper email account informing the administrator that a new registration request is available.

[[images/gatekeeper-access-request.png]]

The figure above shows all the users that have requested access to an instance of Germinate. You can decide if you want to accept, reject or delete a request. Accepting the request grants the user access to the instance of Germinate and they will be able to view and download the data. Rejecting the user will remove the request and send an email to the user informing them that the request has been rejected. You can specify a specific reason for declining the request or just leave the text field blank. Deleting the request will just remove it from the list. No notification email is sent to the user.