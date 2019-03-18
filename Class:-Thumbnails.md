Thumbnails is the core class for interacting with physical thumbnail files.

- [getDefault](#getDefault)
- [get](#get)
- [count](#count)
- [size](#size)
- [first](#first)
- [last](#last)
- [highest](#highest)
- [lowest](#lowest)
- [medium](#medium)
- [original](#original)
- [small](#small)
- [time](#time)
- [delete](#delete)

### getDefault
Get default thumbnail URL

##### Returns
File path or URL

##### Examples
```
$filename = '124jadX_a';
$directory = '2019/03/10';
$url = true;
$thumbnails = new Thumbnails($filename, $directory, $url);
$thumbnails->getDefault();
```

### get
Get all thumbnails for given video

##### Returns
File path or URL

##### Examples
```
$thumbnails->get();
```

### count
Count total thumbnails found for a video

##### Returns
Number of files found

##### Examples
```
$thumbnails->count();
```

### size
Get total size of found thumbnails

##### Returns
Total size of found files in bytes

##### Examples
```
$thumbnails->size();
```
### first
Return first thumbnail

##### Returns
File path or URL

##### Examples
```
$thumbnails->first();
```
### last
Return last thumbnail

##### Returns
File path or URL

##### Examples
```
$thumbnails->last();
```

### highest
Return highest quality thumbnail

##### Returns
File path or URL

##### Examples
```
$thumbnails->highest();
```

### lowest
Return lowest quality thumbnail

##### Returns
File path or URL

##### Examples
```
$thumbnails->lowest();
```

### medium
Return media thumbnail

##### Returns
File path or URL

##### Examples
```
$thumbnails->medium();
```

### original
Return original thumbnail if it exists

##### Returns
File path or URL

##### Examples
```
$thumbnails->original();
```

### small
Return smallest thumbnail

##### Returns
File path or URL

##### Examples
```
$thumbnails->small();
```

### time
Return last modified time of thumbnails

##### Returns
Total duration in seconds

##### Examples
```
$thumbnails->time();
```

### delete
Delete all thumbnails for a video

##### Returns
Boolean

##### Examples
```
$thumbnails->delete();
```

