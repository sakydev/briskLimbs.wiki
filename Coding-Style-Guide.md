BriskLimbs is no longer a tiny project after the very first release and we expect codebase to grow even larger with time. Hence, it is important that we strictly follow coding styles and best practices to keep it clean and manageable and save other developers some time, pulled out hair and boiled out eyes 😉 

### Table of Contents
- [Naming](#naming)
- [Whitespace, Indentation, and Braces](#whitespace-indentation-and-braces)
- [Blank Lines](#blank-lines)
- [Strings and Primitive Types](#strings-and-primitive-types)
- [Comments](#comments)
- [Frontend](#frontend)

#### Naming
###### Files
File names must be either camelCase or lowercase. We strongly suggest to keep file names as short as possible so you don't have to use camelCase but when names are more descriptive, you are welcome to use that. 

```
error.php
upload.php
listUserVideos.php
```
###### Classes
All class file names must be in UpperCamelCase. A file must be named exactly the same as class it represents. 

A few examples of file names are following
```
User.php
Videos.php
SettingsManager.php
```
These classes can then have following content.

```
class User extends Users {
    // code goes here
}
```
```
class Videos {
    // code goes here
}
```
```
class SettingsManager extends Settings {
    // code goes here
}
```

###### Methods
The method name must use camelCase standard. Each method must explicitly describe the scope.

```
public function listUsers() {
    // code here
}

private static function keys() {
    // code here
}
```
###### Functions
Function names must be camelCase staring with a verb. Examples of verb can be is, get, set, compute, refresh, etc.

```
getDuration();
setTitle();
isPlayable();
```
#### Whitespace, Indentation, and Braces
#### Blank Lines
#### Strings and Primitive Types
#### Comments
#### Frontend