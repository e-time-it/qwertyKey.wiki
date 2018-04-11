# Create new Group API

**`POST /api/group`**

## parameters
<pre>
string user_id                
string public_key               mandatory, public_key, NOT encrypted
string group_name                mandatory, name of the new group
string group_description         description of the group
List<string> members_user_ids         list of members that will be joins                                  at the group
</pre>

## error codes
<pre>
500
400   1000 unknown error
      1020 empty user id
      1021 invalid user id
      1033 empty name of the group
      1034 empty list of member user ids
      1035 unknown member user id
</pre>

## response
<pre>
boolean new_group_created
</pre>