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


