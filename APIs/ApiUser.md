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

