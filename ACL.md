###  Access Control List (ACL) File Format

##### ACL Example:

    {
	user1:{
		write:"True",
		commit:"True",
		merge:(<str>,<str>)
	},
	user2:{
		write:"True"
	},
	…
	}

### ACL Attribute Explanation

ACL is in the form of a dictionary of dictionaries. Name of user will be held as the key to the outer dictionary. Write, read, and merge attributes will serve as permissions for each user.

* “write”:
Has a value of “True”, “False”, or time period where merging is or was allowed. Numbers can be added to specify which layer is has that permission.
* “commit”:
Has a value of “True”, “False”, or time period where merging is or was allowed. Numbers can be added to specify which layer is has that permission.
* “merge”:
Has a value of “True”, “False”, or time period where merging is or was allowed. Numbers can be added to specify which layer is has that permission.
