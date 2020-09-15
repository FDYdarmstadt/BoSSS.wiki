When trying to push on gitlab, the following error message is returned: 

`src refspec BRANCHNAME does not match any`

**Solution:** Push with 

`git push origin HEAD:BRANCHNAME`