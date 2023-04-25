## Authorization    $\textcolor{grey}{\textsf{API Key}}$   
* **key**: &nbsp;&nbsp;&nbsp;&nbsp; key
* **value**: &nbsp;&nbsp;&nbsp;&nbsp; \<value>  
------------------------------  

### $\textcolor{green}{\textsf{GET}}$  &nbsp;&nbsp;&nbsp;&nbsp;   Get zone data from [latitude, longitude]     

`{{host}}/api/test/v2/get-zone/?latitude=29&longitude=56` 

Get zone id from longitude and latitude. Returns zone id if the address is represented by Latitude Longitude.   

<details><summary>CLICK ME</summary>
<p>

#### yes, even hidden code blocks!  
```python
print("hello world!")
```

</p>
</details>

#### Error  
If the address falls outside the geography, it will return the following error:  
**error**: &nbsp;&nbsp; Area is not under geofencing  

**Note**: Zone_id is used to get the collection time slot details in **Time slot based on collection date**.   

## Params    
* **latitude**: &nbsp;&nbsp;&nbsp;&nbsp; 29
* **key**: &nbsp;&nbsp;&nbsp;&nbsp; key 
* **longitude**: &nbsp;&nbsp;&nbsp;&nbsp; 56   

Rest API endpoint: &nbsp;&nbsp; 'https://sometest.com/api/test/v2/get-zone/?latitude=29&longitude=56'   

A successful response `200 OK` will look like:   
```  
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
        },
        {
          "id": 3,
          "start_time": "08:00:00",
          "end_time": "09:00:00",
          "slot_time": {
            "start_time": "08:00 AM",
            "end_time": "09:00 AM"
          },
          "slot12_time": {
            "start_time": "08:00 AM",
            "end_time": "09:00 AM"
          }
        },
        {
          "id": 4,
          "start_time": "10:00:00",
          "end_time": "11:00:00",
          "slot_time": {
            "start_time": "10:00 AM",
            "end_time": "11:00 AM"
          },
          "slot12_time": {
            "start_time": "10:00 AM",
            "end_time": "11:00 AM"
          }
        },
        {
          "id": 8,
          "start_time": "11:00:00",
          "end_time": "12:00:00",
          "slot_time": {
            "start_time": "11:00:00",
            "end_time": "12:00:00"
          },
          "slot12_time": {
            "start_time": "11:00 AM",
            "end_time": "12:00 PM"
          }
        },
        {
          "id": 9,
          "start_time": "07:00:00",
          "end_time": "08:00:00",
          "slot_time": {
            "start_time": "07:00:00",
            "end_time": "08:00:00"
          },
          "slot12_time": {
            "start_time": "07:00 AM",
            "end_time": "08:00 AM"
          }
        },
        {
          "id": 51,
          "start_time": "09:00:00",
          "end_time": "10:00:00",
          "slot_time": {
            "start_time": "09:00 AM",
            "end_time": "10:00 AM"
          },
          "slot12_time": {
            "start_time": "09:00 AM",
            "end_time": "10:00 AM"
          }
        },
        {
          "id": 52,
          "start_time": "15:00:00",
          "end_time": "16:00:00",
          "slot_time": {
            "start_time": "03:00 PM",
            "end_time": "04:00 PM"
          },
          "slot12_time": {
            "start_time": "03:00 PM",
            "end_time": "04:00 PM"
          }
        },
        {
          "id": 53,
          "start_time": "16:00:00",
          "end_time": "17:00:00",
          "slot_time": {
            "start_time": "04:00 PM",
            "end_time": "05:00 PM"
          },
          "slot12_time": {
            "start_time": "04:00 PM",
            "end_time": "05:00 PM"
          }
        },
        {
          "id": 54,
          "start_time": "17:00:00",
          "end_time": "18:00:00",
          "slot_time": {
            "start_time": "05:00 PM",
            "end_time": "06:00 PM"
          },
          "slot12_time": {
            "start_time": "05:00 PM",
            "end_time": "06:00 PM"
          }
        },
        {
          "id": 56,
          "start_time": "19:00:00",
          "end_time": "20:00:00",
          "slot_time": {
            "start_time": "07:00 PM",
            "end_time": "08:00 PM"
          },
          "slot12_time": {
            "start_time": "07:00 PM",
            "end_time": "08:00 PM"
          }
        },
        {
          "id": 57,
          "start_time": "20:00:00",
          "end_time": "21:00:00",
          "slot_time": {
            "start_time": "08:00 PM",
            "end_time": "09:00 PM"
          },
          "slot12_time": {
            "start_time": "08:00 PM",
            "end_time": "09:00 PM"
          }
        },
        {
          "id": 55,
          "start_time": "18:00:00",
          "end_time": "19:00:00",
          "slot_time": {
            "start_time": "06:00 PM",
            "end_time": "07:00 PM"
          },
          "slot12_time": {
            "start_time": "06:00 PM",
            "end_time": "07:00 PM"
          }
        },
        {
          "id": 58,
          "start_time": "22:00:00",
          "end_time": "23:00:00",
          "slot_time": {
            "start_time": "10:00 PM",
            "end_time": "11:00 PM"
          },
          "slot12_time": {
            "start_time": "10:00 PM",
            "end_time": "11:00 PM"
          }
        },
        {
          "id": 61,
          "start_time": "14:00:00",
          "end_time": "15:00:00",
          "slot_time": {
            "start_time": "14:00:00",
            "end_time": "15:00:00"
          },
          "slot12_time": {
            "start_time": "02:00 PM",
            "end_time": "03:00 PM"
          }
        },
        {
          "id": 62,
          "start_time": "15:00:00",
          "end_time": "16:00:00",
          "slot_time": {
            "start_time": "15:00:00",
            "end_time": "16:00:00"
          },
          "slot12_time": {
            "start_time": "03:00 PM",
            "end_time": "04:00 PM"
          }
        },
        {
          "id": 63,
          "start_time": "16:00:00",
          "end_time": "17:00:00",
          "slot_time": {
            "start_time": "16:00:00",
            "end_time": "17:00:00"
          },
          "slot12_time": {
            "start_time": "04:00 PM",
            "end_time": "05:00 PM"
          }
        },
        {
          "id": 64,
          "start_time": "22:00:00",
          "end_time": "23:00:00",
          "slot_time": {
            "start_time": "22:00:00",
            "end_time": "23:00:00"
          },
          "slot12_time": {
            "start_time": "10:00 PM",
            "end_time": "11:00 PM"
          }
        },
        {
          "id": 65,
          "start_time": "13:00:00",
          "end_time": "14:00:00",
          "slot_time": {
            "start_time": "13:00:00",
            "end_time": "14:00:00"
          },
          "slot12_time": {
            "start_time": "01:00 PM",
            "end_time": "02:00 PM"
          }
        }
      ],
      "longitude": null,
      "latitude": null
    }
  ]
}  
```


 


