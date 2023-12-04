**on local computer**
```
git branch -D dev
git checkout -b dev master
git push -u origin +dev

git branch -D staging
git checkout -b staging master
git push -u origin +staging
```

***


**on server dev**
```
git fetch
git reset origin/dev --hard
```
***

**on server staging**
```
git fetch
git reset origin/staging --hard
```