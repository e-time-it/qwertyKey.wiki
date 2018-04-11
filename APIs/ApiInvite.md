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
