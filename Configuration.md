## Git Cases
 
The following are Git actions, concerns, and proposed metadata alterations:
 
* Case 1: Commit
When a developer commits code to the repository, Github will attach various attributes:

Repository name, Branch name, SHA-1 hash of current commit, SHA-1 hash of previous commit, timestamps of current commit, commit message, commit description, files modified (names only)
 Toto will use theses attributes to to generate new metadata in order to track changes made by developers.  


* Case 2: Branch
When a developer branches, Toto ignores the branch unless the branch leads back to the head via merging. Branching follows the same rules as committing.
 
* Case 3: Fork
Follows the same rules for Branch.

 
* Case 4: Merge
When merging two branches, there should be no conflicts (github feature). Each commit between the two branches should have an appropriate signature. A check will be done on the signatures in order to validate the metadata of the merging branch to the parent branch that is not within the user’s personal/forked repository. 
 
* Case 5: Rebase
Assumptions made for implementations plan:
Timestamps
If timestamp of a commit is newer than that of a following commit, than it was a rebase,
