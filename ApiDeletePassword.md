# Create new Delete Password API

**`POST /api/deletePassword`**

## parameters
<pre>
string user_id                   mandatory
string[] password                mandatory, a list of password selected
</pre>

## error codes
<pre>
500
400   1000 unknown error
      1020 empty user id
      1021 invalid user_id
      1030 empty password list
      1031 password not found (deleted by another user)
</pre>

## response
<pre>
string[] deletion_done, list deletion's result for each password selected
</pre>