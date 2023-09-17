# Endpoint
/api/callout/{id}/log

**Request types:** GET, POST

## GET Request
/api/callout/{id}/log?page={page_number}&page-size={page_size}
```
Empty Body
```

## GET Response
```
{
   "log": [
      {
         "author": "Display Name",
         "timestamp": "",
         "message": "message body",
         "location": {
            "lat": "<LATITUDE>",
            "long": "<LONGITUDE>"
         }, //nullable
         "photo": {
            "thumbnail_url": "<URL>",
            "image_url": "<URL>"
         }, //nullable
         "update": { //only display fields that were updated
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
                  "long": "<LONGITUDE>"
               },
               "address": {
                  "address": "1234 Main St",
                  "city": "malibu",
                  "state": "ca",
                  "zip": "00000"
               }
            },
            "status": "active",
            "10-22_message": "copter to UCLA" //nullable
         }
      },...
   ],
   "meta": {
      "to": 12, //log messages displayed in range
      "total": 20, //total log messages
      "page": 2, //page of request
      "size": 10 //page size
   }
}
```

## POST Request
```
{
   "message": "message body",
   "location": {
      "lat": "<LATITUDE>",
      "long": "<LONGITUDE>"
   }, //nullable
   "update": {
      <CALL OUT FIELDS THAT WERE UPDATED>
   } //nullable
}
```

## POST Response
```
{
   "id": 3456,
   "status": "success"
}
```

## Post Image Request
**TODO: Multipart POST request**
