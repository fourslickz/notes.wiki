**on local computer**
-------------------------------------------------------
```
git branch -D dev
git checkout -b dev master

git branch -D staging
git checkout -b staging master
```

***


**on server dev**
--------------------------------------------------------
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