# Create new password API

**`POST /api/password`**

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