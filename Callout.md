# Endpoint
/api/callout/{id}

**Request types:** GET, PUT, DELETE

## GET Request
```
Empty Body
```

## GET Response
```
{
   "details": {
      "id": 1234,
      "timestamp": "yyyy'-'MM'-'dd'T'HH:mm:ss'.'SSSSSS'Z'"
      "type": "rescue",
      "my_response": "10-8", //nullable
      "subject": "MW/20",
      "subject_contact": "310-555-0000", //nullable
      "informant": "John Smith", //nullable
      "informant_contact": "310-555-9999", //nullable
      "circs": "description of callout",
      "radio_frequency": "Malibu Metro",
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
      },
      "status": "active", //active, archived, 10-22
      "10-22_message": "copter to UCLA" //nullable
   },
   "personnel": [
      {
         "id": 2345,
         "first_name": "Mark",
         "last_name”: "Jones",
         "response": "10-8", //nullable
      },...
   ],
   "log_info": {
      "last_log_timestamp": "yyyy'-'MM'-'dd'T'HH:mm:ss'.'SSSSSS'Z'",
      "log_count": 8
   }
}
```

## PUT Request
Only required to send the fields that will change. The id field is the only required field for updating a callout.
```
{
   "id": 1234,
   "type": "rescue",
   "subject": "MW/20",
   "subject_contact": "310-555-0000",
   "informant": "John Smith",
   "informant_contact": "310-555-9999",
   "circs": "description of callout",
   "radio_frequency": "Malibu Metro",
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
   },
   "status": "active",
   "10-22_message": "copter to UCLA" //nullable
}
```
## PUT Response
```
{
   "id": 1234,
   "status": "success"
}
```

## DELETE Request
```
{
   "id": 1234
}
```

## DELETE Response
```
{
   "id": 1234,
   "status": "success"
}
```