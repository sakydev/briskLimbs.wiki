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
### owns($username, $video)
##### Parameters
##### Examples

### exists($fields, $value, $fetch)
##### Parameters
##### Examples

### idExists($id)
##### Parameters
##### Examples

### keyExists($key)
##### Parameters
##### Examples

### filenameExists($filename)
##### Parameters
##### Examples

### get($identifier, $type)
##### Parameters
##### Examples

### getField($identifier, $field)
##### Parameters
##### Examples

### getFields($identifier, $fields)
##### Parameters
##### Examples

### setField($field, $value, $identifierValue, $identifier)
##### Parameters
##### Examples

### setFieldBulk($field, $value, $identifierValueArray, $identifier)
##### Parameters
##### Examples

### setFields($fieldValueArray, $identifierValue, $identifier)
##### Parameters
##### Examples

### setFieldsBulk($fieldValueArray, $identifierValueArray, $identifier)
##### Parameters
##### Examples

### getById($id)
##### Parameters
##### Examples

### getByKey($vKey)
##### Parameters
##### Examples

### getByFilename($vKey)
##### Parameters
##### Examples

### getId($identifier)
##### Parameters
##### Examples

### getKey($identifier)
##### Parameters
##### Examples

### getFilename($identifier)
##### Parameters
##### Examples

### getUploaderId($identifier)
##### Parameters
##### Examples

### getUploaderName($identifier)
##### Parameters
##### Examples

### getDate($identifier)
##### Parameters
##### Examples

### getTitle($identifier)
##### Parameters
##### Examples

### getDescription($identifier)
##### Parameters
##### Examples

### getScope($identifier)
##### Parameters
##### Examples

### getFeatured($identifier)
##### Parameters
##### Examples

### getStatus($identifier)
##### Parameters
##### Examples

### getQualities($identifier)
##### Parameters
##### Examples

### getDuration($identifier)
##### Parameters
##### Examples

### getThumbnailsCount($identifier)
##### Parameters
##### Examples

### getViews($identifier)
##### Parameters
##### Examples

### getComments($identifier)
##### Parameters
##### Examples

### getState($identifier)
##### Parameters
##### Examples

### list($parameters)
##### Parameters
##### Examples

### listTrending($limit, $parameters)
##### Parameters
##### Examples

### listFresh($limit, $parameters)
##### Parameters
##### Examples

### listByState($state, $limit, $parameters)
##### Parameters
##### Examples

### listActive($limit, $parameters)
##### Parameters
##### Examples

### listInactive($limit, $parameters)
##### Parameters
##### Examples

### listByStatus($status, $limit, $parameters)
##### Parameters
##### Examples

### listSuccessful($limit, $parameters)
##### Parameters
##### Examples

### listPending($limit, $parameters)
##### Parameters
##### Examples

### listFailed($limit, $parameters)
##### Parameters
##### Examples

### listByScope($scope, $limit, $parameters)
##### Parameters
##### Examples

### listPublic($limit, $parameters)
##### Parameters
##### Examples

### listPrivate($limit, $parameters)
##### Parameters
##### Examples

### listUnlist($limit, $parameters)
##### Parameters
##### Examples

### listByUploader($uploader, $limit, $parameters)
##### Parameters
##### Examples

### count($parameters)
##### Parameters
##### Examples

### countActive($parameters)
##### Parameters
##### Examples

### countInactive($parameters)
##### Parameters
##### Examples

### countSuccessful($parameters)
##### Parameters
##### Examples

### countPending($parameters)
##### Parameters
##### Examples

### countFailed($parameters)
##### Parameters
##### Examples

### validateUpload($fileData)
##### Parameters
##### Examples

### validateUpdate($fields)
##### Parameters
##### Examples

### validateInsert($fields)
##### Parameters
##### Examples

### validatePermissions($video)
##### Parameters
##### Examples

### activate($video)
##### Parameters
##### Examples

### bulkActivate($videosArray, $identifier)
##### Parameters
##### Examples

### deactivate($video)
##### Parameters
##### Examples

### bulkDeactivate($videosArray, $identifier)
##### Parameters
##### Examples

### feature($video)
##### Parameters
##### Examples

### unfeature($video)
##### Parameters
##### Examples

### delete($video)
##### Parameters
##### Examples

### bulkDelete($videosArray)
##### Parameters
##### Examples

### createKey()
##### Parameters
##### Examples

### createFilename()
##### Parameters
##### Examples

### upload($fileData)
##### Parameters
##### Examples

### insert($form)
##### Parameters
##### Examples

### update($identifier, $details)
##### Parameters
##### Examples

### setViews($video, $views)
##### Parameters
##### Examples

### setComments($video, $comments)
##### Parameters
##### Examples