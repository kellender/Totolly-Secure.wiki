# To Run ctrl.py
To get help:
```
python ctrl.py -h
```

To empty permissions JSON file:
```
python ctrl.py -f
```

To delete permissions:
```
python ctrl.py -d <username>
python ctrl.py -d <username> -p <permission>
```

To add permissions:
```
python ctrl.py -u <username> -p <permission> -s <"YYYY-MM-DD HH-MM-SS"> -e <"YYYY-MM-DD HH-MM-SS"> -l <#,#,#,...> -b <#,#,#,...>
python ctrl.py -u <username> -p <permission> -s <bool> -e <bool> -l <bool> -b <bool>
```

Example:
```
python ctrl.py -u "John Doe <johndoe@random.com>" -p merge -s "2015-12-12 00:00:00" -e true -l 0,1 -b "0 1 2"
python ctrl.py -u "John Doe <johndoe@random.com>" -p commit -s true -e true -l true -b true
python ctrl.py -u "John Doe <johndoe@random.com>" -p write -s true -e true -l 0,1 -b true
python ctrl.py -d "John Doe <johndoe@random.com>" -p merge
python ctrl.py -d "John Doe <johndoe@random.com>"
python ctrl.py -f
```

Definitions
```
-u, --user:         Username	(i.e: "John Doe <johndoe@random.com>")  
-p, --permission:   Permission	(i.e: commit, merge, write)  
-s, --start:        Start Time	(i.e: "2015-12-12 00:00:00", true, false)  
-e, --end:          End Time	(i.e: "2015-12-12 00:00:00", true, false)  
-l, --layer:        Layer		(i.e: 0,1,2 or "0 1 2" or true or false)  
-b, --branch:       Branch		(i.e: 0,1,2 or "0 1 2" or true or false)  
-d, --delete:       Delete  
-f, --flush:        Flush  
-h, --help:         Help  
```
  
The current system generates a JSON file named "acl.json" which "metadata_lib.py" via "parse_repository.py" will use to run checks against "parse_repository.py"'s metadata dictionary which is also found in "metadata.json".
  
# To Run Totolly Secure's Algorithm
Ideally you will have already ran "ctrl.py" and have generated an "acess control list" file in the current directory which will be used in the following steps. One must sepcify the file name of the acl list, otherwise script will check for "acl.json" in the current directory:

To get help:
```
python build.py -h
```

To run the build:
```
python build.py <Repository URL> -a <acl file name>
```

To clone a branch and run:
```
python build.py <Repository URL> -b <branch name> -a <acl file name>
```

To run the specify a path and run:
```
python build.py <Repository URL> -b <branch name> -p <path> -a <acl file name>
```

Example:
```
python build.py https://www.github.com/kellender/Totolly-Secure
python build.py https://www.github.com/kellender/Totolly-Secure -b Permissions
python build.py https://www.github.com/kellender/Totolly-Secure -b Permissions -p ./Dependencies/Totolly-Secure
python build.py https://www.github.com/kellender/Totolly-Secure -a acl.json
python build.py https://www.github.com/kellender/Totolly-Secure -b Permissions -a acl.json
python build.py https://www.github.com/kellender/Totolly-Secure -b Permissions -p ./Dependencies/Totolly-Secure -a acl.json
```

Definitions
```
-b, --branch:       Branch       (i.e: Branch name of repository)  
-a, --acl:          ACL          (i.e: ACL file name in the current directory)  
-p, --path:         Path         (i.e: ./Dependencies/Repository_name)  
-h, --help:         Help  
```