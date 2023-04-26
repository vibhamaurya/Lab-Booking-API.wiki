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

**Note:** use start_time and end_time if you are unsure of what to use from time_slots.   

#### Error    
`400 Bad Request`   
Case | Message |
-- | ---- 
The API Key is invalid and doesn't match | Invalid key, Please provide a valid key
The customer_zone id doesn't match. | Please Provide a valid zone id
The collection_date is the past date from the current date | Past date entered
Collection_date is not in date format YYYY-MM-DD | Incorrect format. Should be YYYY-MM-DD   

------------------------------  


### $\textcolor{green}{\textsf{GET}}$  &nbsp;&nbsp;&nbsp;&nbsp;   Package data  

Rest API endpoint: &nbsp;&nbsp; `{{host}}/api/v1/package/center-crmdata/`   

This API endpoint returns the package details list based on packages selected by the partner.   

#### Request:  

##### Query Params  
**org_type** &nbsp;&nbsp; string &nbsp;&nbsp; $\textcolor{gray}{\textsf{homedex}}$     

#### Response:   
- name 
- pacakge_id 
- description
- code
- package_center_prices     

A successful response `200 OK` will look like:   
```json
{
  "links": {
    "next": null,
    "previous": null
  },
  "count": 2,
  "page_size": 50,
  "results": [
    {
      "id": 10591,
      "slug": "medibuddy",
      "name": "Medibuddy Package",
      "description": "Medibuddy Package",
      "details": "",
      "recommended_gender": null,
      "recommended_age": null,
      "tat_time": null,
      "is_premium": false,
      "fasting_time": null,
      "is_addon": false,
      "code": "MI017",
      "addon_price": null,
      "tat_time_duration": "1 00:00:00",
      "parameter": 1,
      "package_center_prices": {
        "package_price": 200,
        "offer_price": 100,
        "addon_price": null,
        "tat_time": null
      }
    }
  ]
}
```

**Note:** code parameter in results is used to create booking for a specific package.   

#### Error    
`400 Bad Request`   
Case | Message |
-- | ---- 
The API Key is invalid and doesn't match | Invalid key, Please provide a valid key    

------------------------

### $\textcolor{green}{\textsf{GET}}$  &nbsp;&nbsp;&nbsp;&nbsp;   Coupon  

Rest API endpoint: &nbsp;&nbsp; `{{host}}/api/v1/coupon/center/partner-data/`   

This REST API endpoint is used to fetch coupon details using coupon code.
   

#### Response:   
- coupon_id 
- name 
- code
- minimum_price
- discount
- org_type     

A successful response `200 OK` will look like:   
```json
{
  "links": {
    "next": null,
    "previous": null
  },
  "count": 1,
  "page_size": 50,
  "results": [
    {
      "coupon_id": "374",
      "name": "MEDDIBUDDY10",
      "code": "MEDDIBUDDY10",
      "minimum_price": 500,
      "discount": 10,
      "usergroup": [],
      "discount_type": "amount",
      "valid_once_per_user": false,
      "is_active": true,
      "tnc": "",
      "org_type": "homedx",
      "customer": {},
      "is_red_cash": false
    }
  ]
}
```

**Note:** coupon_id is used to apply a discount on the total amount. It is used for "create booking" REST API endpoint.   

#### Error    
`400 Bad Request`   
Case | Message |
-- | ---- 
The API Key is invalid and doesn't match | Invalid key, Please provide a valid key    

------------------------

### $\textcolor{orange}{\textsf{POST}}$  &nbsp;&nbsp;&nbsp;&nbsp;   Create Booking    

Rest API endpoint: &nbsp;&nbsp; `{{host}}/api/v1/booking/open-data/`   

This API endpoint is used to create bookings.     

##### Query Params  

Params | Required | Description | Example
---|---|---|---
Booking_date | Yes | Date YYYY-MM-DD format and not enter past date from current date | 2022-02-07
Collection_date | Yes | Date YYYY-MM-DD format and not enter past date from current date | 2022-02-07
Collection_slot | Yes | Integer- Enter Valid collection slot from Time slot based API | 4
Customer_name | Yes | String - max length: 200 | some name
Customer_age | Yes | Integer : Valid age | 30
Customer_gender | Yes | String - Valid Values - Male and Female | Male
Customer_email | Yes | Valid Email id | test@test.com
Customer_phonenumber | Yes | A valid phone number is 10 digits | 123456789
Customer_altphonenumber | Yes | A valid phone number is 10 digits| 1234567899
Customer_whatsapppnumber | Yes | A valid phone number is 10 digits | 123456789
Customer_address | Yes | String - max length: 200 | 140, ABC Road
Customer_landmark | Yes | String - max length: 200 | Some landmark
Address_line2 | Yes | String - max length: 200 | more address
Customer_areapincode | Yes | String - A valid pincode is 6 digit | 123456
Customer_longitude | Yes | longitude | 77.37493
Customer_latitude | Yes | latitude | 28.11456
Customer_aadhar | No | Aadhaar number is a 12-digit | 123456123456
Passport_number | No | valid passport number | 1234567b121
Is_credit | No | boolean (if true it means PREPAID otherwise COD) | true
Client_refid | No | String - max length: 20 | 12231
Package_code | Yes | Package id with coma separated | ["0po9"]
Coupon_applied | No | coupon code [If any] | 123
Designation | Yes | String - max length: 10 | Mr
D.O.B | Yes | Date YYYY-MM-DD | 1980-06-03
Book_for | Yes | String - max length: 20 | Self
Additional_member | No | array | []
Pincode | Yes | String field | "123456"
