This is a sample document of an original API.   

## Authorization &nbsp;&nbsp;&nbsp;&nbsp; $\textcolor{grey}{\textsf{API Key}}$   
* **key**: &nbsp;&nbsp;&nbsp;&nbsp; key
* **value**: &nbsp;&nbsp;&nbsp;&nbsp; \<value>  
------------------------------  

### $\textcolor{green}{\textsf{GET}}$  &nbsp;&nbsp;&nbsp;&nbsp;   Get zone data from [latitude, longitude]     

Rest API endpoint: &nbsp;&nbsp; `{{host}}/api/test/v2/get-zone/?latitude=29&longitude=56`    

Get zone id from longitude and latitude. Returns zone id if the address is represented by Latitude Longitude.    

#### Request:  

##### Query Params    
|Params|Mandatory|Format/Type|Example|Remark|   
---|---|---|---|---  
|longitude|Yes|-|56|-|  
|latitude|Yes|-|29|-|   
|key|Yes|-|key|-|  

#### Response:   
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

**Note**: Zone_id is used to get the collection time slot details in **Time slot based on collection date**. 

#### Error   
   
If the address falls outside the geography, it will return the following error:   
   
**error**: &nbsp;&nbsp; Area is not under geofencing   

------------------------------  


### $\textcolor{green}{\textsf{GET}}$  &nbsp;&nbsp;&nbsp;&nbsp;   Time slot based on collection date and customer zone  

Rest API endpoint: &nbsp;&nbsp; `{{host}}/api/v1/booking/center_booking_slot_collection_date/?collection_date=2022-07-20&customer_zone=1`   

This API endpoint returns the list of available time slot details in the parsed zone id and date of collection of samples.   

#### Request:  

##### Query Params    
  
|Params|Mandatory|Format/Type|Example|Remark|   
---|---|---|---|---   
|collection_date|Yes|YYYY-MM-DD|2022-07-20|-|   
|customer_zone|Yes|zone_id|1|zone_id can be fetched from 'Get zone data from [latitude, longitude]' API endpoint details|   

**Note:** use start_time and end_time if you are unsure of what to use from time_slots   

#### Response:   
- time_slots 
- slots_id 
- start_time
- end_time
- available_slots
- maximum number of booking slots that are available in the zone and given time slot and date.   

A successful response `200 OK` will look like:   
```json
{
  "results": [
    {
      "id": 1,
      "zone_data": {
        "time_slots": [
          {
            "id": 9,
            "start_time": "05:30:00",
            "end_time": "06:00:00",
            "available_slots": -2,
            "maxbookingslot": 7,
            "start_time_12hr": "05:30 AM",
            "end_time_12hr": "06:00 AM",
            "start_time1hr": [
              "05:30:00"
            ],
            "end_time1hr": "06:00:00"
          }
        ]
      }
    }
  ]
}  
```
