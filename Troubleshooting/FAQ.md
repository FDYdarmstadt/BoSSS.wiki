When trying to push into the remote branch, the following error message is returned: 

`src refspec BRANCHNAME does not match any`

**Solution:** Push with 

`git push origin HEAD:BRANCHNAME`