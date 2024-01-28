```
$auth = app('firebase.auth');
$uid = 'XNYgwbqx8hUOGZgtYaozW2G1tabc';
$updatedUser = $auth->changeUserPassword($uid, 'your_new_password');
```