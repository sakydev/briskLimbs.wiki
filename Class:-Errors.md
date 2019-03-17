Errors is a tiny class for globally managing errors in BriskLimbs.

- [add](#add)
- [collect](#collect)

### add 
Add a new error message

##### Parameters
###### [string] $message
Error message to be added

##### Example
```
$errors = new Errors();
$errors->add('Failed to login');
```
### collect
Fetch all added errors

##### Returns
An array of all added messages

##### Example
```
$errors->collect()
```