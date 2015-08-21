Welcome to the gitautomatetest wiki!

Test-1:

Obtain personal key and use it to push to this repo.

```
# http://stackoverflow.com/questions/18935539/authenticate-with-github-using-token
git remote rm origin
git remote add origin  https://neotheicebird:d83c47359839df3a63808a44b0c41cd92b6cfc91@github.com/neotheicebird/gitautomatetest.git    # obviously, this key is fake. But this is how it is done.

# Once this is set we can do
git push

# git wont worry about username or passwords in this repo anymore.
```

Test-2

Use GitPython to do the same thing as Test-1
[solution](https://github.com/neotheicebird/gitautomatetest/blob/master/git_push.py)
