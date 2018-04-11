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