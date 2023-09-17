# Home Endpoint
/api/home

**Request types:** GET

## GET Request
```
Empty Body
```

## GET Response
```
{
   "active_callouts": [
      {
         "id": 1234,
         "type": "rescue",
         "timestamp": "yyyy'-'MM'-'dd'T'HH:mm:ss'.'SSSSSS'Z'", //UTC Timestamp
         "responded": 2, //sum of 10-8 and 10-19
         "subject": "MW/20",
         "my_response": "10-8" //nullable,
         "log_count": 3 //count of log entries for callout
         "location": {
            "label": "description of location" //nullable,
            "coordinates": {
               "lat": "<LATITUDE>",
               "long": "<LONGITUDE>"
            }, //nullable
            "address": {
               "address": "1234 Main St",
               "city": "malibu",
               "state": "ca",
               "zip": "00000"
            } //nullable
         }
      },...
   ],
   "archived_callouts: [
      {
         "id": 1234,
         "type": "rescue",
         "timestamp": "yyyy'-'MM'-'dd'T'HH:mm:ss'.'SSSSSS'Z'", //UTC Timestamp
         "responded": 2, //sum of 10-8 and 10-19
         "subject": "MW/20",
         "my_response": "10-8" //nullable,
         "log_count": 3 //count of log entries for callout
         "location": {
            "label": "description of location" //nullable,
            "coordinates": {
               "lat": "<LATITUDE>",
               "long": "<LONGITUDE"
            }, //nullable
            "address": {
               "address": "1234 Main St",
               "city": "malibu",
               "state": "ca",
               "zip": "00000"
            } //nullable
         }
      },...
   ]
}
```