# Invite user API

**`POST /api/invite`**

## parameters
`string e-mail`    mandatory, a valid e-mail address

## error codes
<pre>
500
400   1000 unknown error
      1001 empty or invalid e-mail address
      1002 already registered user
</pre>

## response
`string invite_id`