# Create Login API

**`POST /api/login`**

## parameters
<pre>
string email            mandatory, email of the registration
string password         mandatory, password to connect to webSite
</pre>

## error codes
<pre>
500
400   1000 unknown error
      1029 empty email
      1030 invalid email
      1032 empty password of webSite
      1050 invalid password of webSite
</pre>

## response
<pre>
string user public_key
string user_id
</pre>

***