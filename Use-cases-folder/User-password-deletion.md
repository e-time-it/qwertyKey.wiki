# User password deletion
* Once Alice has entered in her qwertyKey private home page, the system retrieves the list of her passwords and some info related to the specific password (ie: for what the password is used);
* Alice selects one or more password she wants to delete;
* The system asks Alice if she is sure to remove the selected passwords, showing her two possibilities: cancel (to deny the operation); ok (to confirm the deletion of the selected password);
* Alice chooses to cancel the operation: nothing will be done;
* Alice chooses to delete password:
   * if Alice is the owner of the password
      * the system removes the password selected from the database, for her and for the other users
      * the system sends an email to all the users who shared the specific password, notifying them that Alice has been deleted the specific password;
   * if Alice is not the owner of the password:
      * the system removes the password selected from the database, for herself only
* The system shows Alice that the selected password has been correctly removed