# Create new Group API

**`POST /api/newGroup`**

## parameters
<pre>
string user_id                
string public_key               mandatory, public_key, NOT encrypted
string groupName                mandatory, name of the new group
string groupDescription         description of the group
string groupPermession          mandatory, permission of the group                                  on passwords(read only, read/write) 
List<string> memberName         list of members that will be joins                                  at the group
List<string> passwordOfGroup    list of passwords that members of                                   the groups can access
</pre>

## error codes
<pre>
500
400   1000 unknown error
      1020 empty user id
      1021 invalid user_id
      1033 empty name of the group
      1034 empty permission of the group
</pre>

## response
<pre>
boolean new_group_created
</pre>