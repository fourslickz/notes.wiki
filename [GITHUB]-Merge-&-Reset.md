**RESET :**
```
1. git fetch
2. git checkout master
3. git pull (already update)
4. git branch  (check branch dev/staging)
5. git branch -D dev (hapus branch bila ada)
6. git checkout -b dev master (create branch dev dari local master)
7. git push -u origin +dev (forced update)
```

***

**MERGE:**
```
1. git branch (check listed branch)
2. git checkout SSP-001-BE (working branch)
3. git fetch
4. git checkout dev
5. git pull
6. git merge SSP-001-BE
7. git push -u origin dev (tanpa tanda plus)
```