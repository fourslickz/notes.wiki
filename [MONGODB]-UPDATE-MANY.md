```
db.chapter_comments.updateMany(
  { isMigrated: true }, // Match documents where `isMigrated` is false
  { $set: { isMigrated: false } }
)
```