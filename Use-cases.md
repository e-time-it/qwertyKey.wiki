# User registration
* Alice opens the public home page of the qwertyKey;
* The system retrieves and shows the public home page, containing the link to the registration page; 
* Alice clicks on the link to the registration page;
* The system retrieves and shows the registration page with the e-mail text field;
* Alice enters the e-mail field and clicks on the register button;
* The system saves the user into the database;
* The system sends an e-mail message to the e-mail address of the user with the URL to the password setting page;
* The system shows the welcome page with the instructions to be followed to complete the registration;
* Alice clicks on the URL contained in the e-mail she just received;
* The system retrieves and shows the password setting page with the password and confirm password text fields (tbd password strength policies);
* Alice enters her own password and clicks on the save button;
* The system saves the user password into the database;
* The system shows the asymmetric keys generation page, with the text field to enter the password 
 to be used to encrypt the private key;
* Alice enters the private key encryption password;
* The system on the client side generates the key pair;
* The system on the client side encrypts the private key with the private key encryption password;
* The system stores the public key and the encrypted private key;
* The system retrieves and shows the private home page with the service functionalities.