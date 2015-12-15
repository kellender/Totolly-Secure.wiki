ACL is in the form of a dictionary of dictionaries. Name of user will be held as the key to the outer dictionary. Write, read, and merge attributes will serve as permissions for each user.	

	{
	    "Martin Aeschlimann <martinae@microsoft.com>": {
	        "write": {
	            "start": "2015-11-19 00:00:00", 
	            "layer": [
	                "0", 
	                "1", 
	                "2"
	            ], 
	            "end": true, 
	            "branch": true
	        }, 
	        "commit": {
	            "start": "2015-11-19 00:00:00", 
	            "layer": [
	                "0", 
	                "1", 
	                "2"
	            ], 
	            "end": true, 
	            "branch": true
	        }, 
	        "merge": {
	            "start": "2015-11-19 00:00:00", 
	            "layer": [
	                "0", 
	                "1", 
	                "2"
	            ], 
	            "end": true, 
	            "branch": true
	        }
	    }, 
	    "Jan Karger <punkerat76@gmail.com>": {
	        "write": {
	            "start": "2014-12-01 00-00-00", 
	            "layer": [
	                "0", 
	                "1"
	            ], 
	            "end": "2015-12-11 00-00-00"
	        }, 
	        "merge": {
	            "start": "2014-12-01 00-00-00", 
	            "layer": [
	                "0", 
	                "1"
	            ], 
	            "end": "2015-12-11 00-00-00"
	        }, 
	        "commit": {
	            "start": "2014-12-01 00-00-00", 
	            "layer": [
	                "0", 
	                "1"
	            ], 
	            "end": "2015-12-11 00-00-00"
	        }
	    },
	    ...
	}

### ACL Attribute Explanation

* "user":    Name of programmer with an email address appended
*  "merge":   Key for dictionary of permissions for merging
*  "commit":  Key for dictionary of permissions for commit
* "write":   Key for dictionary of permissions for write
*  "start":   Start date when permission grants; if bool value of true, start time is open or ambigious
*  "end":     End date when permission expires; if bool value of true, end time is open or ambigious
* "layer":   List of layers that permission grants; if bool value of true, all layers are included or else none are
*  "branch":  List of branches that permission grants; if bool value of true, all branches are included or else none are

