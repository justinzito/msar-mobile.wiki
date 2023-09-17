# Endpoint
/api/callout/create

**Request types:** POST

## POST Request
```
{
   "type": "rescue", //required
   "subject": "MW/20", //required
   "subject_contact": "310-555-0000",
   "informant": "John Smith",
   "informant_contact": "310-555-9999",
   "circs": "description of callout", //required
   "radio_frequency": "Malibu Metro", //required
   "location": {
      "label": "description of location"
      "coordinates": {
         "lat": "<LATITUDE>",
         "long": "<LONGITUDE>"
      }, //nullable
      "address": {
         "address": "1234 Main St",
         "city": "malibu",
         "state": "ca",
         "zip": "00000"
      } //label, coordinates, or address is required
   },
   "status": "active",
   "10-22_message": "copter to UCLA"
}
```
## POST Response
```
{
   "id": 1234, //returns id of newly created callout
   "status": "success"
}
```