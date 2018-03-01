# Invite user API

**`POST /api/invite`**

## parameters
<pre>
string e-mail    mandatory, a valid e-mail address
</pre>

## error codes
<pre>
500
400   1000 unknown error
      1001 empty e-mail address
      1002 invalid e-mail address
      1003 already registered user
</pre>

## response
<pre>
string invite_id
</pre>

***

# Create user API

**`POST /api/user`**

## parameters
<pre>
string password                mandatory, password, NOT encrypted
string password_reset_token    mandatory, password, NOT encrypted
</pre>

## error codes
<pre>
500
400   1000 unknown error
      1010 empty password
      1011 invalid password
      1012 empty password_reset_token
      1013 invalid password_reset_token
      1014 expired password_reset_token
</pre>

## response
<pre>
string user_id
</pre>

***

# Create key pair API

**`POST /api/key`**

## parameters
<pre>
string user_id                 mandatory, user id
string public_key              mandatory, public key, NOT encrypted
string private_key             mandatory, private key, encrypted
</pre>

## error codes
<pre>
500
400   1000 unknown error
      1020 empty user id
      1021 invalid user_id
      1022 key pair already set for the user
      1023 empty public key
      1024 empty private key
</pre>

## response
<pre>
<i>empty</i>
</pre>


***

# Check user right API

**`POST /api/checkUser`**

## parameters
<pre>
string user_id
string public_key     mandatory, public_key, NOT encrypted
</pre>

## error codes
<pre>
500
400     1000 unknown error
        1020 empty user id
        1021 invalid user_id
        1023 empty public key
        1025 invalid public_key
</pre>

## response
<pre>
boolean user_logged 
</pre>

***


# Create new password API

**`POST /api/newPassword`**

## parameters
<pre>
string user_id                
string public_key       mandatory, public_key, NOT encrypted
string name             mandatory, name of the new password
string webSiteLink      mandatory, link of the webSite
string email            mandatory, email of the registration 
string user_id          mandatory, user id to connect to webSite
string password         mandatory, password to connect to webSite
</pre>

## error codes
<pre>
500
400   1000 unknown error
      1020 empty user id
      1021 invalid user_id
      1023 empty public key
      1025 invalid public_key
      1026 empty name of the webSite password
      1027 empty link
      1028 invalid link
      1029 empty email
      1030 invalid email
      1031 empty user id of webSite
      1032 empty password of webSite
</pre>

## response
<pre>
boolean new_password_created
</pre>

***


# Create new Group API

**`POST /api/newGroup`**

## parameters
<pre>
string user_id                
string public_key               mandatory, public_key, NOT encrypted
string groupName                mandatory, name of the new group
string groupDescription         description of the group
string groupPermession          mandatory, permission of the group                                  on passwords(read only, read/write) 
List<string> memberName         list of members that will be joins                                  at the group
List<string> passwordOfGroup    list of passwords that members of                                   the groups can access
</pre>

## error codes
<pre>
500
400   1000 unknown error
      1020 empty user id
      1021 invalid user_id
      1033 empty name of the group
      1034 empty permission of the group
</pre>

## response
<pre>
boolean new_group_created
</pre>
