Files is the core class for interacting with physical video files.

- [getDefault](#getDefault)
- [get](#get)
- [count](#count)
- [size](#size)
- [first](#first)
- [last](#last)
- [highest](#highest)
- [lowest](#lowest)
- [time](#time)
- [delete](#delete)


### getDefault
Get default file URL

##### Returns
String url

##### Example
```
$filename = '247JA_k214';
$directory = '2019/03/11';
$url = true;

$files = new Files($filename, $directory, $url);
$files->getDefault(); 
```
### get
Get all files for given video

##### Parameters
###### [string] $path [optional]
Direct path to scan for files

##### Returns
An array with matching file paths

##### Example
```
$files->get();
```

### count
Count total files found for a video

##### Returns
Integer

##### Example
```
$files->count();
```
### size
Get total size of found files

##### Returns
Integer size in KB

##### Example
```
$files->size();
```
### first
Get first video file

##### Returns
String

##### Example
```
$files->first();
```

### last
Get last video file

##### Returns
String

##### Example
```
$files->last();
```
### highest
Get highest quality video file

##### Returns
String

##### Example
```
$files->highest();
```

### lowest
Get lowest quality video file

##### Returns
String

##### Example
```
$files->lowest();
```
### time
Get last modified time of files

##### Returns
Integer timestamp

##### Example
```
$files->time();
```

### delete
Delete all files for a video

##### Returns
Boolean

##### Example
```
$files->delete();
```