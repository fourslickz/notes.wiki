**WRITE**
```
const fs = require('fs');
fs.writeFile('log.txt', 'Hello Node', function (err) {
  if (err) throw err;
  console.log('It\'s saved!');
}); 
```

***

**APPEND**

Asynchronously:
```
const fs = require('fs');

fs.appendFile('message.txt', 'data to append', function (err) {
  if (err) throw err;
  console.log('Saved!');
});
```
Synchronously:
```
const fs = require('fs');

fs.appendFileSync('message.txt', 'data to append');
```
