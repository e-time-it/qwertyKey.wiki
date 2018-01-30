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
