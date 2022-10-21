# Packets allowed
The packets need to be sent with JSON-format with a indicator of what kind it is. The server will check for a type tag that needs to be either the value "sensor" or "client".

## The packet to the server
The packet that should be sent in a JSON format. At minimum it needs to contain a "command" keyword
```JSON
{
"command": "Command Keyword",
"param1": "Some Parameter",
"param2": "Some other parameters"
......
}
```

## Client type
If the JSON is tagged with type "client", it will focus on retrieving information from the DB. The different values that will be supported are:

- Room: List with different room IDs to recieve data from
- AfterTime*: A time date in the format dd-mm-yyyyThh:mm or simply dd-mm-yyyy
- BeforeTime*: Same time date as in the previous format

\* is Optional but can be used to not get unnecessary amount of data and reduce the time for the response

And example of a JSON format sent back for the information of room C220 and C221 between the period 00:00-00:01 on the 13 of October would look like this:
```JSON
{
"C220":[
  {"Time": "13-10-2022T00:00",
  "Temp": 23.5
  },
  {"Time": "13-10-2022T00:01",
   "Temp": 22
  }],
"C221":[
  {"Time": "13-10-2022T00:00",
   "Temp": 13
  },
  {"Time": "13-10-2022T00:01",
   "Temp": 15
  }]
}
```
## Sensor type
If the JSON is tagged with type "sensor" it will check if the node's mac Address is within it's database. If it is the server will look for the following information within the packet:

- Temp: A int value

