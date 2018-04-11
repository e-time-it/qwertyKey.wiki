# User create-new-password

* Alice clicks on the button to insert a new password
* If the private key is not yet decrypted
    * the system asks to Alice to insert the private key encryption password (PKEP);
    * the system checks if the PKEP is correct and decrypt the private key;
* The system retrieves and show the page that contains:
    * input field for Name 
    * input field for web site link
    * input field for Email 
    * input field for UserID
    * input field for password
* Alice fills the fields with the right information and then clicks on the Save button
* The system crypts everything has been inserted by Alice (web site link, email, userID etc.), except the Name 
* The system saves all data into database
* The system returns a feedback to Alice to say the operation was fine
* The system redirects to the private home page