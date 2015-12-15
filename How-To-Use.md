# To Run Totolly Secure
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