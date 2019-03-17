Conversion class is responsible for all media processing. This includes video info extraction, thumbnails creation and video conversion to multiple qualities including 240, 360, 480, 720 and 1080.

- [details](#details)
- [duration](#duration)
- [createThumbnails](#createThumbnails)
- [possibleQualities](#possibleQualities)
- [extracts](#extracts)
- [process](#process)
- [remove](#remove)

### details
Extracts video details

##### Parameters
###### [string] $path
Direct path of video file

###### [boolean] $jsonDecode [optional]
Decodes extracted json before returning

##### Returns
Raw JSON or an array of extracted media data

##### Examples
```
$conversion = new Conversion($filename, $directory, $path, $logs);
$conversion->details($this->path, true);
```

### duration
Extracts video duration

##### Parameters
##### Returns
##### Examples
```
```

### createThumbnails
Creates video thumbnails

##### Parameters
##### Returns
##### Examples
```
```

### possibleQualities
Determines video qualities that can be generated for given video

##### Parameters
##### Returns
##### Examples
```
```

### process
Handles main process of video conversion. This function extracts video details, determines output qualities, generates thumbnails and generates video

##### Parameters
##### Returns
##### Examples
```
```

### remove
Removes a file 

##### Parameters
##### Returns
##### Examples
```
```
