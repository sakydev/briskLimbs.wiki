Settings is the core class for handling Settings CRUD and other actions. This class is globally

- [initialize](#initialize)
- [get](#get)
- [set](#set)
- [bulkSet](#bulkSet)
- [fetch](#fetch)
- [reFetch](#reFetch)
- [allowSignups](#allowSignups)
- [allowUploads](#allowUploads)

### initialize 
Fetch settings from database and make ready for all other methods

##### Returns
An array of all settings

##### Examples
```
$settings = new Settings($database);
$settings->initialize();
```

### get 
Get a setting

##### Parameters
###### [string] $name
Name of setting to fetch

###### [boolean] $fromDb [optional]
If false then returns from array fetched on initialization. If true then selects from database. 

##### Returns
Mixed value of given setting

##### Examples
```
$settings->get('core_url');
```

### set 
Update a setting's value

##### Parameters
###### [string] $name
Name of setting to update

###### [mixed] $value
New value to add

##### Returns
Boolean

##### Examples
```
$settings->set('featured', 10);
```

### bulkSet 
Update multiple settings

##### Parameters
###### [array] $fields
An assoc. array with fields and values to update

##### Returns
Boolean

##### Examples
```
$fields = array('core_url' => 'http://newurl', 'allow_uploads' => 'no');
$settings->bulkSet($fields);
```

### fetch 
Get all settings that were fetched during initialization

##### Returns
Array

##### Examples
```
$settings->fetch();
```

### reFetch 
Re-select from database 

##### Returns
Array

##### Examples
``
$settings->reFetch();
``
### allowSignups 
Check if signups are allowed

##### Returns
Boolean

##### Examples
```
$settings->allowSignups();
```
### allowUploads 
Check if uploads are allowed

##### Returns
Boolean

##### Examples
```
$settings->allowUploads();
```
