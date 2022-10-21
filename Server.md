# Packets allowed
The packets need to be sent with JSON-format with a indicator of what kind it is.

The packet that should be sent in a JSON format. At minimum it needs to contain a "command" keyword
```JSON
{
"command": "Command Keyword",
"param1": "Some Parameter",
"param2": "Some other parameters"
}
```
### Command supported
The commands in works will be working like following:
|Command|Mandatory Parameters|Optional Parameters|
|-------|------|------|
|GetRoomTemp|Rom: Array|StartDate: DateTime <br> EndDate: DateTime|
|GetRooms||FilterName: String|
|Login|Username: String <br> Password: String||
|Login|API-Key: String ||
|\*AddTemp|Rom: String <br> Temp: int||

\* Requires Login 

