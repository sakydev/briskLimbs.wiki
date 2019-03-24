User class extends Users class and is a helpful wrapper to interact with single user's data.

- [fetch](#fetch)
- [name](#name)
- [userId](#userId)
- [email](#email)
- [level](#level)
- [date](#date)
- [status](#status)
- [dob](#dob)
- [bio](#bio)

### fetch
Fetches initial data for user and makes other methods available

##### Returns
##### Examples
```
$user = new User(823);
$user->fetch();
```

### name
Get username of user

##### Examples
```
$user->name();
```

### userId
Get userid of user

##### Examples
```
$user->id();
```

### email
Get email of user

##### Examples
```
$user->email();
```

### level
Get level of user

##### Examples
```
$user->level();
```

### date
Get signup date of user

##### Examples
```
$user->date();
```

### status
Get status of user

##### Examples
```
$user->status();
```

### dob
Get date of birth of user

##### Examples
```
$user->dob();
```

### bio
Get bio of user

##### Examples
```
$user->bio();
```
