# Create unshare password API

**`POST /api/unshare`**

## parameters
<pre>
string user_id                
string public_key        mandatory, public_key, NOT encrypted
string password_id       mandatory, id of the password
string unshare_user_id   user id to unshare password with
string unshare_group_id  gruop id to unshare password with
</pre>

## error codes
<pre>
500
400   1000 unknown error
      1020 empty user id
      1021 invalid user_id
      1023 empty public key
      1025 invalid public_key
      1040 empty password_id
      1041 invalid password_id
      1042 empty unshare_user_id
      1043 invalid unshare_user_id
      1044 empty unshare_group_id
      1045 invalid unshare_group_id
</pre>

## response
<pre>
boolean unshare_password
</pre>

***