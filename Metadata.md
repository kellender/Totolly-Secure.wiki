A "metadata.json" file should have been created outlining the information about the git tree.  
A "violations.json" file should have been created listing all the commit hashes as keys and an associate string value as errors or warnings about the git tree based on the "acl.json" file which was set before hand. If the string is empty or "", this means there are no errors or warnings.
  
# Metadata Format
```
{
    "612efb5ded0fc3b417a9e272c62a5d170b18695b": {
        "code_reviewed": "False", 
        "child1": "bf35ff2159f6fe94e763f00c6651994aa520f48d", 
        "layer": 1, 
        "branch": 9, 
        "committer": "Jan Karger <punkerat76@gmail.com>", 
        "author": "Jan Karger <punkerat76@gmail.com>", 
        "parent1": "c703e36c0b3f2dbf910c0a7ddb957a04ec81a9e5", 
        "commit_type": "commit", 
        "commit_timestamp": "2015-11-19 10:37:16 +0100", 
        "author_timestamp": "2015-11-19 10:37:16 +0100"
    }, 
    "19888e6822aed62eb7665a36679262248c9cb1c5": {
        "code_reviewed": "False", 
        "child1": "046b87e06724d22aea61e8e0e5a304c03e1e2ea5", 
        "layer": 0, 
        "branch": 0, 
        "committer": "Benjamin Pasero <benjpas@microsoft.com>", 
        "author": "Benjamin Pasero <benjpas@microsoft.com>", 
        "parent1": "2c7bfe53b26d005af0b1cbb87c675140863f4718", 
        "commit_type": "commit", 
        "commit_timestamp": "2015-11-20 13:00:28 +0100", 
        "author_timestamp": "2015-11-20 13:00:28 +0100"
    }, 
    "6e94b27e06cef23a84fca0aff18b7702dc670014": {
        "code_reviewed": "False", 
        "child1": "cc24139a40632ce4b0b7d124871b5cb86b9be060", 
        "layer": 0, 
        "branch": 0, 
        "committer": "Benjamin Pasero <benjpas@microsoft.com>", 
        "author": "Benjamin Pasero <benjpas@microsoft.com>", 
        "parent1": "01751b055930bb27dc1e0c1ca0599aba19b9c5ff", 
        "commit_type": "commit", 
        "commit_timestamp": "2015-11-20 08:42:27 +0100", 
        "author_timestamp": "2015-11-20 08:42:27 +0100"
    }, 
    "60d10f9ae3b052cbad8a65579f7586d0a883e2ee": {
        "code_reviewed": "False", 
        "child1": "c7db0af7e3b1a20242e0600169b77baebaf16e2f", 
        "layer": 0, 
        "branch": 0, 
        "committer": "Andre Weinand <aweinand@microsoft.com>", 
        "author": "Andre Weinand <aweinand@microsoft.com>", 
        "parent1": "ccc4c18231004e1b7c1c6b7ee50eeb3c5d8d288a", 
        "commit_type": "commit", 
        "commit_timestamp": "2015-11-20 15:34:13 +0100", 
        "author_timestamp": "2015-11-20 15:33:32 +0100"
    }, 
    "2ebf742c9444b23f7daaeebe5e28c708ac33dd95": {
        "code_reviewed": "False", 
        "child1": "1bdaaaea404281f4f248fab70bede7d6ac60e99f", 
        "child2": "a8c6596266df01acd4fac3529091795476f0cec7", 
        "branch": 0, 
        "committer": "Chris Dias <chris@diasfam.com>", 
        "author": "Chris Dias <chris@diasfam.com>", 
        "layer": 0, 
        "parent1": "80299a8d4902cd92354f2525a44de7166d6187ce", 
        "commit_type": "pre-branch/fork", 
        "commit_timestamp": "2015-11-15 21:59:34 +0100", 
        "author_timestamp": "2015-11-15 21:59:34 +0100"
    }, 
    "8f82b037fe9a5e8210dcd345bdb69fba0ff50f81": {
        "code_reviewed": "False", 
        "child1": "ef99de7936d45c4199fa51b5654130dafefabe68", 
        "layer": 0, 
        "branch": 0, 
        "committer": "Martin Aeschlimann <martinae@microsoft.com>", 
        "author": "Martin Aeschlimann <martinae@microsoft.com>", 
        "parent1": "d62a44820f684b5bce629f191e6c53da36acaf3e", 
        "commit_type": "commit", 
        "commit_timestamp": "2015-11-13 18:17:22 +0100", 
        "author_timestamp": "2015-11-13 18:17:22 +0100"
    }, 
    "9159003d6c5b36ece74f2acd401750c7a1778241": {
        "code_reviewed": "True", 
        "child1": "15ddb39bed219c79a0930fca6f32f354d64da17b", 
        "layer": 0, 
        "branch": 0, 
        "committer": "Martin Aeschlimann <martinae@microsoft.com>", 
        "author": "Martin Aeschlimann <martinae@microsoft.com>", 
        "parent2": "f7bd7e8fb3c17ec209d223e5cfa696bfd55064f8", 
        "parent1": "ad5c5295647f4c1b418cb07616ee648faa4e83f1", 
        "commit_type": "merge", 
        "commit_timestamp": "2015-11-20 16:18:02 +0100", 
        "author_timestamp": "2015-11-20 16:18:02 +0100"
    }, 
    "9731e5287c97a08005303359d299ab8ea6d6449e": {
        "code_reviewed": "False", 
        "child1": "b703e6779c1e309cfa5d40e9dbe5d0df4b4eb352", 
        "child2": "0c3603a554578788aec82c4d972bf796b1914c96", 
        "branch": 0, 
        "committer": "Joao Moreno <jomo@microsoft.com>", 
        "author": "Joao Moreno <jomo@microsoft.com>", 
        "layer": 0, 
        "parent1": "a0c6a74e24cce5b673c88cd67382ccbb063ea164", 
        "commit_type": "pre-branch/fork", 
        "commit_timestamp": "2015-11-20 09:24:36 +0100", 
        "author_timestamp": "2015-11-20 09:24:36 +0100"
    },
    ...
}
```
  
Definitions
 ```
 "code_reviewed":		Checks whether author's code has been merged by another person
 "childN":				Hash of the next commit in time; if N is greater than 1, there is at least 1 branch or fork
 "layer":				Number of merges away from the master repository a branch is; 0 is master
 "branch":				Unique branch number given to a respository; 0 is master
 "committer"			Committer that pushed
 "author":				Writer/author/Owner of code
 "parentN":				Hash of previous commit in time, if N is greater than 1, there is at least 1 merge
 "commit_type":			Commit type may be commit (regular update or push), merge, or branch/fork
 "commit_timestamp"		Timestamp for commit being pushed/committed
 "author_timestamp":	Timestamp for written code being pushed/committed
 ```
   
# ACL Format
```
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
```
  
Definitions
 ```
 "user":	Name of programmer with an email address appended
 "merge":	Key for dictionary of permissions for merging
 "commit":	Key for dictionary of permissions for commit
 "write":	Key for dictionary of permissions for write
 "start":	Start date when permission grants; if bool value of true, start time is open or ambigious
 "end":		End date when permission expires; if bool value of true, end time is open or ambigious
 "layer":	List of layers that permission grants; if bool value of true, all layers are included or else none are
 "branch":	List of branches that permission grants; if bool value of true, all branches are included or else none are
 ```