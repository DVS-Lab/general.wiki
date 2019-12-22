Version control for our code helps us keep track of changes and reproducibility. With [datalad](https://www.datalad.org), we can similar version control over our data.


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