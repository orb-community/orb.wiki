# UI TESTS <br>

## Login scenarios <br>

### Happy paths:
1. Go to Register an account page by pressing the button on login page
   - Given User is on the ORB login page 
   - When Press register link 
   - Then Register an account page should be displayed

2. Register an account
   - Given User is on the register page                                                                                                                                             
   - When Complete the form with "valid" full name, "valid" email address, "valid" password  and "same" password on repeat
   - Then Register button "should" be enabled                                                                                                                                       
   - And New account "should" be registered                                                                                                                                         
   - And Login using referred email address and password "should" be enabled  

3. Login using registered email address and correct password
   - Given User is on the ORB login page                                            
   - When Enter "registered" email address             
   - And Enter "correct" password                           
   - And Press the ORB button Log In
   - Then Access to ORB "should" be enabled

4. Change password from a existing account
   - Given user is on the ORB profile page
   - When insert new password
   - And insert the same new password on confirmation password
   - And insert the old password
   - And press save button on change password session
   - Then password should be changed
   - And login using the new password should be enabled

5. Go to request password page
   - Given user is on the login ORB page
   - And already have an account registered
   - When click on "Forgot Password?" link
   - Then request password page should be opened

6. Request password
   - Given user is on request password page
   - When enter the registered email address
   - And press "Request Password" button
   - Then an email should be send with a link to reset the password

### Unhappy paths 

Unhappy paths follow the same steps as the happy paths and just changes the data

1. Login using unregistered email address and correct password
2. Login using registered email address and incorrect password
3. Login using unregistered email address and incorrect password
4. Request a link to reset password with an invalid email address
5. Register an account with different passwords
6. Register an account with less than 8 characters
7. Register an account with more than 50 characters


## Sink management scenarios <br>

### Happy paths:
1. Add a new sink with valid name, type and remote host and without other information.
2. Add a new sink with all information valid
3. Edit existing sink by the edit button on “all sinks” page
4. Visualize existing sink
5. Edit existing sink by the edit button on visualize existing sink page
6. Remove existing sink writing sink’s name correctly
7. Filter sinks by Name
8. Filter sinks by Description
9. Filter sinks by Type
10. Filter sinks by Status
11. Filter sinks by Tags

### Unhappy paths:
1. Add a new sink without any information
2. Add a new sink without Name
3. Add a new sink with invalid Name
4. Add a new sink without Type
5. Add a new sink with invalid Type
6. Add a new sink without Remote Host
7. Add a new sink with invalid Remote Host
8. Remove existing sink writing sink’s name incorrectly
