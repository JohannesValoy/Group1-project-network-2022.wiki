# Server

## Packets allowed
The packets need to be sent with JSON-format with a indicator of what kind it is. The server will check for a type tag that needs to be either the value "sensor" or "client".

### Client type
If the JSON is tagged with type "client", it will focus on retrieving information from the DB. The different values that will be supported are:

- Room: List with different room IDs
- AfterTime: A time date in the format dd-mm-yyyy::hh:mm or simply dd-mm-yyyy
- BeforeTime: Same time date as in the previous format