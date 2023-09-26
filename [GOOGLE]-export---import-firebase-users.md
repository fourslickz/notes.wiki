RTFM
```
https://firebase.google.com/docs/cli/auth
```

***
**login**
```
firebase login
```

***

**show projects**
```
firebase projects:list
```

***

**export**
```
firebase auth:export users.json --format=json --project yourProjectId 
```

***

**password hash parameters**
```
hash_config {
  algorithm: SCRYPT,
  base64_signer_key: <long string of random characters>,
  base64_salt_separator: <short string of random characters>,
  rounds: 8,
  mem_cost: 14,
}
```

***

**import**
```
firebase auth:import users.json --hash-algo=SCRYPT --hash-key=<long string of random characters> --salt-separator=<short string of random characters> --rounds=8 --mem-cost=4 --project yourNewProjects
```