Logs is a tiny class that makes it easy for developers to write helpful logs for background processes.

- [initialize](#initialize)
- [exists](#exists)
- [write](#write)
- [read](#read)

### initialize
Create initial log data

##### Returns
Boolean

##### Example
```
$logs = new Logs('file.log');
$logs->initialize();
```
### exists
Check if file used to init already exists

##### Returns
Boolean

##### Example
```
$logs->exists();
```

### write
Write data to log file

##### Parameters
###### [string] $txt
Data to write on new line

###### [boolean] $print [optional]
Prints data before writing

##### Returns
Boolean
##### Example
```
$logs->write('Log has been started', true);
```

### read
Reads data from specified file

##### Returns
Data fetched from file

##### Example
```
$logs->read();
```