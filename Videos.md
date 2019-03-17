Videos class usage and examples

- [initialize](#initialize)
- [column](#column)
- [owns](#owns)
- [exists](#exists)
- [idExists](#idExists)
- [keyExists](#keyExists)
- [filenameExists](#filenameExists)
- [get](#get)
- [getField](#getField)
- [getFields](#getFields)
- [setField](#setField)
- [setFieldBulk](#setFieldBulk)
- [setFields](#setFields)
- [setFieldsBulk](#setFieldsBulk)
- [getById](#getById)
- [getByKey](#getByKey)
- [getByFilename](#getByFilename)
- [getId](#getId)
- [getKey](#getKey)
- [getFilename](#getFilename)
- [getUploaderId](#getUploaderId)
- [getUploaderName](#getUploaderName)
- [getDate](#getDate)
- [getTitle](#getTitle)
- [getDescription](#getDescription)
- [getScope](#getScope)
- [getFeatured](#getFeatured)
- [getStatus](#getStatus)
- [getQualities](#getQualities)
- [getDuration](#getDuration)
- [getThumbnailsCount](#getThumbnailsCount)
- [getViews](#getViews)
- [getComments](#getComments)
- [getState](#getState)
- [list](#list)
- [listTrending](#listTrending)
- [listFresh](#listFresh)
- [listByState](#listByState)
- [listActive](#listActive)
- [listInactive](#listInactive)
- [listByStatus](#listByStatus)
- [listSuccessful](#listSuccessful)
- [listPending](#listPending)
- [listFailed](#listFailed)
- [listByScope](#listByScope)
- [listPublic](#listPublic)
- [listPrivate](#listPrivate)
- [listUnlist](#listUnlist)
- [listByUploader](#listByUploader)
- [count](#count)
- [countActive](#countActive)
- [parameters](#parameters)
- [countInactive](#countInactive)
- [countSuccessful](#countSuccessful)
- [countPending](#countPending)
- [countFailed](#countFailed)
- [validateUpload](#validateUpload)
- [validateUpdate](#validateUpdate)
- [validateInsert](#validateInsert)
- [validatePermissions](#validatePermissions)
- [activate](#activate)
- [bulkActivate](#bulkActivate)
- [deactivate](#deactivate)
- [bulkDeactivate](#bulkDeactivate)
- [feature](#feature)
- [unfeature](#unfeature)
- [delete](#delete)
- [bulkDelete](#bulkDelete)
- [createKey](#createKey)
- [createFilename](#createFilename)
- [upload](#upload)
- [insert](#insert)
- [update](#update)
- [setViews](#setViews)
- [setComments](#setComments)

### initialize
Thus method creates required variables and makes things ready for all other parameters. This is a required method when creating new Videos() object.

##### Parameters
###### [object] $database [optional]
You can pass already initialized Database object or functional will automatically try to use global object.

##### Examples
```
$videos = new Videos();
$videos->intialize();
```
### column
This method determines if given value is video id (int) or vkey (string)

##### Parameters
###### [mixed] $identifier
Any videoid or vkey

##### Returns
Returns 'id' or 'vkey' depending on value provided.

##### Examples
```
$videos->column(1412); // outputs id
$videos->column('7v0cw_tPRm'); // outputs vkey
```
### owns
Check if a video is owned by certain user. 
##### Parameters
###### [string] $username
Username to check ownership against.

###### [mixed] $video
Videoid or vkey for video to be checked for ownership.

##### Returns
This returns boolean value. Please note that all Admin (user with level 1) own all videos and this will return true if user is Admin even if uploader is different.

##### Examples
```
$videos->owns('stark', 1412);
$videos->owns('jon', '7v0cw_tPRm');
```

### exists($fields, $value, $fetch)
##### Parameters
##### Returns
##### Examples

### idExists($id)
##### Parameters
##### Returns
##### Examples

### keyExists($key)
##### Parameters
##### Returns
##### Examples

### filenameExists($filename)
##### Parameters
##### Returns
##### Examples

### get($identifier, $type)
##### Parameters
##### Returns
##### Examples

### getField($identifier, $field)
##### Parameters
##### Returns
##### Examples

### getFields($identifier, $fields)
##### Parameters
##### Returns
##### Examples

### setField($field, $value, $identifierValue, $identifier)
##### Parameters
##### Returns
##### Examples

### setFieldBulk($field, $value, $identifierValueArray, $identifier)
##### Parameters
##### Returns
##### Examples

### setFields($fieldValueArray, $identifierValue, $identifier)
##### Parameters
##### Returns
##### Examples

### setFieldsBulk($fieldValueArray, $identifierValueArray, $identifier)
##### Parameters
##### Returns
##### Examples

### getById($id)
##### Parameters
##### Returns
##### Examples

### getByKey($vKey)
##### Parameters
##### Returns
##### Examples

### getByFilename($vKey)
##### Parameters
##### Returns
##### Examples

### getId($identifier)
##### Parameters
##### Returns
##### Examples

### getKey($identifier)
##### Parameters
##### Returns
##### Examples

### getFilename($identifier)
##### Parameters
##### Returns
##### Examples

### getUploaderId($identifier)
##### Parameters
##### Returns
##### Examples

### getUploaderName($identifier)
##### Parameters
##### Returns
##### Examples

### getDate($identifier)
##### Parameters
##### Returns
##### Examples

### getTitle($identifier)
##### Parameters
##### Returns
##### Examples

### getDescription($identifier)
##### Parameters
##### Returns
##### Examples

### getScope($identifier)
##### Parameters
##### Returns
##### Examples

### getFeatured($identifier)
##### Parameters
##### Returns
##### Examples

### getStatus($identifier)
##### Parameters
##### Returns
##### Examples

### getQualities($identifier)
##### Parameters
##### Returns
##### Examples

### getDuration($identifier)
##### Parameters
##### Returns
##### Examples

### getThumbnailsCount($identifier)
##### Parameters
##### Returns
##### Examples

### getViews($identifier)
##### Parameters
##### Returns
##### Examples

### getComments($identifier)
##### Parameters
##### Returns
##### Examples

### getState($identifier)
##### Parameters
##### Returns
##### Examples

### list($parameters)
##### Parameters
##### Returns
##### Examples

### listTrending($limit, $parameters)
##### Parameters
##### Returns
##### Examples

### listFresh($limit, $parameters)
##### Parameters
##### Returns
##### Examples

### listByState($state, $limit, $parameters)
##### Parameters
##### Returns
##### Examples

### listActive($limit, $parameters)
##### Parameters
##### Returns
##### Examples

### listInactive($limit, $parameters)
##### Parameters
##### Returns
##### Examples

### listByStatus($status, $limit, $parameters)
##### Parameters
##### Returns
##### Examples

### listSuccessful($limit, $parameters)
##### Parameters
##### Returns
##### Examples

### listPending($limit, $parameters)
##### Parameters
##### Returns
##### Examples

### listFailed($limit, $parameters)
##### Parameters
##### Returns
##### Examples

### listByScope($scope, $limit, $parameters)
##### Parameters
##### Returns
##### Examples

### listPublic($limit, $parameters)
##### Parameters
##### Returns
##### Examples

### listPrivate($limit, $parameters)
##### Parameters
##### Returns
##### Examples

### listUnlist($limit, $parameters)
##### Parameters
##### Returns
##### Examples

### listByUploader($uploader, $limit, $parameters)
##### Parameters
##### Returns
##### Examples

### count($parameters)
##### Parameters
##### Returns
##### Examples

### countActive($parameters)
##### Parameters
##### Returns
##### Examples

### countInactive($parameters)
##### Parameters
##### Returns
##### Examples

### countSuccessful($parameters)
##### Parameters
##### Returns
##### Examples

### countPending($parameters)
##### Parameters
##### Returns
##### Examples

### countFailed($parameters)
##### Parameters
##### Returns
##### Examples

### validateUpload($fileData)
##### Parameters
##### Returns
##### Examples

### validateUpdate($fields)
##### Parameters
##### Returns
##### Examples

### validateInsert($fields)
##### Parameters
##### Returns
##### Examples

### validatePermissions($video)
##### Parameters
##### Returns
##### Examples

### activate($video)
##### Parameters
##### Returns
##### Examples

### bulkActivate($videosArray, $identifier)
##### Parameters
##### Returns
##### Examples

### deactivate($video)
##### Parameters
##### Returns
##### Examples

### bulkDeactivate($videosArray, $identifier)
##### Parameters
##### Returns
##### Examples

### feature($video)
##### Parameters
##### Returns
##### Examples

### unfeature($video)
##### Parameters
##### Returns
##### Examples

### delete($video)
##### Parameters
##### Returns
##### Examples

### bulkDelete($videosArray)
##### Parameters
##### Returns
##### Examples

### createKey()
##### Parameters
##### Returns
##### Examples

### createFilename()
##### Parameters
##### Returns
##### Examples

### upload($fileData)
##### Parameters
##### Returns
##### Examples

### insert($form)
##### Parameters
##### Returns
##### Examples

### update($identifier, $details)
##### Parameters
##### Returns
##### Examples

### setViews($video, $views)
##### Parameters
##### Returns
##### Examples

### setComments($video, $comments)
##### Parameters
##### Returns
##### Examples