## UPDATE PASSWORD
```
$auth = app('firebase.auth');
$uid = 'MnhVhqS8wTXKHE3NHIBOogkeQaS2';
$updatedUser = $auth->changeUserPassword($uid, 'your_new_password');
```

## DISABLE & REVOKE TOKEN
```
$auth = app('firebase.auth');
$user = $auth->getUser('MnhVhqS8wTXKHE3NHIBOogkeQaS2');
$auth->updateUser($user->uid, [
    'disabled' => true,
]);

$user = Modules\DynamicToken\Entities\SocmedUser::where('firebaseUID','MnhVhqS8wTXKHE3NHIBOogkeQaS2')->first()
$tokenIds = Modules\DynamicToken\Entities\SocmedUser::where('firebaseUID','MnhVhqS8wTXKHE3NHIBOogkeQaS2')->first()->tokens()->pluck('id');
DB::table('oauth_refresh_tokens')->whereIn('access_token_id', $tokenIds)->delete();
$user->tokens()->update(['revoked' => true]);
```

## CREATE SPECIAL UID
```
$auth = app('Kreait\Firebase\Contract\Auth');

$user = $auth->createUser([
    'uid' => '123456789',
    'email' => 'user@example.com',
    'password' => 'Password123!',
    'displayName' => 'John Doe',
    'emailVerified' => true,
]);
```