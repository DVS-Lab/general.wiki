Version control for our code helps us keep track of changes and reproducibility. With [datalad](https://www.datalad.org), we can similar version control over our data.

# What we need to know.
There's a lot of great information online about datalad, so I won't regurgitate it here. If you need a comprehensive overview, read through the [datalad handbook](http://handbook.datalad.org/en/latest/index.html). There's also a nice [cheat sheet](http://handbook.datalad.org/en/latest/basics/101-136-cheatsheet.html) of the main commands. Here are some key datalad commands to focus on:
* `datalad save -m "what you did"` -- similar to `git commit -am "what you did"`
* unlock -- 
* re

# Troubleshooting 

Definitely have to unlock files, which can be annoying:
```
    return os.stat(filename).st_size
FileNotFoundError: [Errno 2] No such file or directory: '/data/sub-157/func/sub-157_task-sharedreward_run-01_bold.nii.gz'
(base) tug87422@cla18994 /data/projects/srndna-test $ cd bids/sub-157/
(base) tug87422@cla18994 /data/projects/srndna-test/bids/sub-157 $ datalad unlock -r .
```

# Setting things up (draft) 

```
# for testing
datalad create --description "creating srndna-test dataset" -c text2git srndna-test
Cd srndna-test
datalad create-sibling-github srndna-test -s DVS-Lab --github-organization DVS-Lab

git remote add origin https://github.com/DVS-Lab/srndna-test
git push -f origin master
git push --set-upstream origin master

cp /data/tools/general/.gitignore .
cp /data/tools/general/LICENSE .
git add .
git commit -m "add license and .gitignore tuned for python"

cp ../ds.srndna/.gitattributes .
git commit -am "tune for heudiconv and imaging"

# add stable scripts from srndna
cp ../srndna-all/*.sh .
cp ../srndna-all/*.m .
cp ../srndna-all/*.py .
git add .
git commit -m "add scripts from srndna repo"

```