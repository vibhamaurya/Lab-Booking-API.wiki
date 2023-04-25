## Authorization &nbsp;&nbsp;&nbsp;&nbsp; $\textcolor{grey}{\textsf{API Key}}$   
* **key**: &nbsp;&nbsp;&nbsp;&nbsp; key
* **value**: &nbsp;&nbsp;&nbsp;&nbsp; \<value>  
------------------------------  

### $\textcolor{green}{\textsf{GET}}$  &nbsp;&nbsp;&nbsp;&nbsp;   Get zone data from [latitude, longitude]     

`{{host}}/api/test/v2/get-zone/?latitude=29&longitude=56` 

Get zone id from longitude and latitude. Returns zone id if the address is represented by Latitude Longitude.   

#### Error  
If the address falls outside the geography, it will return the following error:  
**error**: &nbsp;&nbsp; Area is not under geofencing  

**Note**: Zone_id is used to get the collection time slot details in **Time slot based on collection date**.   

## Params    
* **latitude**: &nbsp;&nbsp;&nbsp;&nbsp; 29
* **key**: &nbsp;&nbsp;&nbsp;&nbsp; key 
* **longitude**: &nbsp;&nbsp;&nbsp;&nbsp; 56   

Rest API endpoint: &nbsp;&nbsp; `https://sometest.com/api/test/v2/get-zone/?latitude=29&longitude=56`   

A successful response `200 OK` will look like:   
```json  
{
  "links": {
    "next": null,
    "previous": null
  },
  "count": 1,
  "page_size": 25,
  "results": [
    {
      "id": 1,
      "time_slots": [
        {
          "id": 2,
          "start_time": "06:00:00",
          "end_time": "07:00:00",
          "slot_time": {
            "start_time": "06:00 AM",
            "end_time": "07:00 AM"
          },
          "slot12_time": {
            "start_time": "06:00 AM",
            "end_time": "07:00 AM"
          }
        }],
        }
      ],
      "longitude": null,
      "latitude": null
    }
```
        



 


