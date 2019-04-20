Addons class enables developers to build or enhance chunks of features which can be enabled / disabled with a simple click. 

- [idle](#idle)
- [count](#count)
- [list](#list)
- [exists](#exists)
- [active](#active)
- [inactive](#inactive)
- [install](#install)
- [get](#get)
- [getField](#getField)
- [getFields](#getFields)
- [displayName](#displayName)
- [version](#version)
- [description](#description)
- [author](#author)
- [status](#status)
- [directory](#directory)
- [setField](#setField)
- [setFields](#setFields)
- [activate](#activate)
- [bulkActivate](#bulkActivate)
- [deactivate](#deactivate)
- [bulkDeactivate](#bulkDeactivate)
- [uninstall](#uninstall)
- [bulkUninstall](#bulkUninstall)
- [load](#load)
- [addHook](#addHook)
- [addMenu](#addMenu)
- [display](#display)
- [url](#url)
- [addTrigger](#addTrigger)

### idle
Scans Addons directory and returns list of addons available to be installed

##### Returns
An array with details of all found addons

##### Examples
```
$addons->idle();
```

### count
Counts total installed addons

##### Parameters
###### [array] $parameters [optional]
An array of parameters to filter by. See details of these options in [list](#list) section.

##### Returns
Total number of addons installed 

##### Examples
```
// count all installed addons
$addons->count(); 
```
```
// counts addons by author tommy_shelby
$parameters = array('author' => 'tommy_shleby'); 
$addons->count($parameters));
```

### list
List Addons matching several dynamic parameters. 

##### Parameters
###### [array] $parameters [optional]
An array of parameters to match videos against. This array can contain any of columns from 'videos' table. You can select values using =, >, >=, < or <= to have more control. 

##### Returns
An array consisting of videos that matched pattern after $limit was applied.

##### Examples
```
// list addons by specific author
$parameters['author'] = 'jon';
$addons->list($parameters);
```
```
// list addons with version higher than 1
$parameters['version'] = array('1', '>');
$addons->list($parameters);
```
### exists
Check if an addon is installed

##### Parameters
###### [string] $name
Name of addon to check

##### Returns
Boolean

##### Examples
```
$addons->exists('developer_tools');
```

### listActive
List active addons

###### [array] $parameters [optional]
Additional parameters to apply 

##### Returns
An array of addons matching parameters.

##### Examples
```
// get 10 active addons
$addons->listActive(10);
```

### listInactive
List inactive addons

###### [array] $parameters [optional]
Additional parameters to apply 

##### Returns
An array of addons matching parameters.

##### Examples
```
// get 10 installed but inactive addons
$addons->listInactive(10);
```

### install
Installs an addon

##### Parameters
###### [string] $name
Name of addon to install 

##### Returns
Integer ID of installed addon

##### Examples
```
$addons->install('tags_dip');
```

### get
Get all details for an addon

##### Parameters
###### [string] $name
Name of addon to get details for

##### Returns
An array with all details

##### Examples
```
$addons->get('social_crow');
```

### getField
Get a single field of an addon

##### Parameters
###### [string] $name
Name of addon

###### [string] $field 
Field to get

##### Returns
An array with details

##### Examples
```
$addons->getField('tags_dip', 'version'); // get version
```
```
$addons->getField('tags_dip', 'description'); // get description
```

### getFields
Get multiple fields of an addon

###### [string] $name
name to search for

###### [array] $fields
A list of fields to fetch 

##### Returns
An array of data consisting of fields requested only.

##### Examples
```
// get author and version
$addons->getFields('tags_dip', array('author','version'));
```

### displayName
Get an addon's display name

##### Parameters
###### [string] $name
Internal name of addon 

##### Returns
Display name of addon

##### Examples
```
$addons->displayName('tags_dip'); // tagsDip
```

### version
Get an addon's version

##### Parameters
###### [string] $name
Internal name of addon 

##### Returns
Integer version

##### Examples
```
$addons->version('tags_dip'); // 1.0
```

### description
Get an addon's description

##### Parameters
###### [string] $name
Internal name of addon 

##### Returns
String description of addon

##### Examples
```
$addons->description('tags_dip'); // "This allows you to insert custom tags"
```

### author
Get an addon's author name

##### Parameters
###### [string] $name
Internal name of addon 

##### Returns
Author name of addon

##### Examples
```
$addons->author('tags_dip'); // BriskLimbs
```

### status
Get an addon's status

##### Parameters
###### [string] $name
Internal name of addon 

##### Returns
Status of addon

##### Examples
```
$addons->status('tags_dip');
```

### directory
Get an addon's directory

##### Parameters
###### [string] $name
Internal name of addon 

##### Returns
Full directory path of addon

##### Examples
```
$addons->directory('tags_dip'); // /var/www/html/addons/tagsDip
```

### setField
Update a single field of single addon

##### Parameters
##### Returns
##### Examples
```
```

### setFieldBulk
update a single field of multiple addons

##### Parameters
##### Returns
##### Examples
```
```

### setFields
update multiple fields of single video

##### Parameters
##### Returns
##### Examples
```
```

### setFieldsBulk
update multiple columns of multiple addons

##### Parameters
##### Returns
##### Examples
```
```


### activate
Set addon state to active

##### Parameters
##### Returns
##### Examples
```
```

### bulkActivate
Set addon state to active for multiple addons

##### Parameters
##### Returns
##### Examples
```
```

### deactivate
Set addon state to inactive

##### Parameters
##### Returns
##### Examples
```
```

### bulkDeactivate
Set addon state to inactive for multiple addons

##### Parameters
##### Returns
##### Examples
```
```

### uninstall
Uninstall an addon

##### Parameters
##### Returns
##### Examples
```
```

### bulkUninstall
Uninstall multiple addons

##### Parameters
##### Returns
##### Examples
```
```

### load
Loads all active functions by requiring their main files during BriskLimbs init phase

##### Parameters
##### Returns
##### Examples
```
```

### addHook
Adds an addon hook to inject functionality

##### Parameters
##### Returns
##### Examples
```
```

### addMenu
Adds a new menu in admin area

##### Parameters
##### Returns
##### Examples
```
```

### display
Display template file in admin area from addon 
##### Parameters
##### Returns
##### Examples
```
```

### url
Returns URL for an addon

##### Parameters
##### Returns
##### Examples
```
```

### addTrigger
Register a new trigger

##### Parameters
##### Returns
##### Examples
```
```