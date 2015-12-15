A "metadata.json" file should have been created outlining the information about the git tree.  
A "violations.json" file should have been created listing all the commit hashes as keys and an associate string value as errors or warnings about the git tree based on the "acl.json" file which was set before hand. If the string is empty or "", this means there are no errors or warnings.
  
#### Example Metadata:

    {
    "612efb5ded0fc3b417a9e272c62a5d170b18695b": {
        "code_reviewed": "False", 
        "child1": "bf35ff2159f6fe94e763f00c6651994aa520f48d", 
        "layer": 1, 
        "branch": "branch9", 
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
        "branch": "master", 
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
        "branch": "master", 
        "committer": "Benjamin Pasero <benjpas@microsoft.com>", 
        "author": "Benjamin Pasero <benjpas@microsoft.com>", 
        "parent1": "01751b055930bb27dc1e0c1ca0599aba19b9c5ff", 
        "commit_type": "commit", 
        "commit_timestamp": "2015-11-20 08:42:27 +0100", 
        "author_timestamp": "2015-11-20 08:42:27 +0100"
    },
    …
	}

### Metadata Attribute Explanation




* A metadata key is hash of a commit. All commits’ hash will be entered in this metadata dictionary. The value of this key (or hash) is the commit’s metadata in the form of a dictionary.

* “code_reviewed”:
Has the value “True” or “False” to denote whether the commit or the merged branch was code reviewed.
“childN”:
The child commit(s) of any given commit.	

![](http://imgur.com/pgzCVt8.png)

* “parentN”:
	The parent commit(s) of any given commit. 

![](http://imgur.com/TSyClcE.png)

* “layer”:
For each repository that is x number of merges away from the master repository, x becomes the value for the “layer” key. Master repository will be assigned as layer 0.

![](http://imgur.com/BPgaKrY.png)
* “branch”:
Every unique repository will have a unique branch name as numbered by Totolly Secure’s algorithm.

![](http://imgur.com/kkX7m6R.png)
* “committer”:
The committer of the code; could be different from the author. It’s made of the committer’s name and email.

* “author”:
The author of the code; could be different from the committer. It’s made of the author’s name and email.

* “commit\_type”:
The type of commit, either “merge”, “pre-branch/fork”, “commit” (for regular commits), “HEAD” (for the latest commit), and “TAIL” (for the initial commit).

* “commit\_timestamp”:
	The time at which the code was committed in a “ISO 8601-like format”.

* “author\_timestamp”:
	The time at which the code was authored in a “ISO 8601-like format”.

