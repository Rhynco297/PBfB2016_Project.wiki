***
If another contributer (or you yourself) accidentally deleted or wrongly edited a file, it can still be undone.
The following code will help with this:

**git checkout HEAD~1**  Go back 1 commit in time (1 can be substituted for different numbers to go further back)

***
There is a merge conflict with when pulling: 

<<<<<<< txt ===== txt2 >>>>>>>

GitHub does not know how to merge the files or which version to update.

Edit, commit and push file to resolve this issue