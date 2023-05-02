## Introduction
This document is an example of an API developed for online lab bookings for the patient's sample collection, pick-up, and report delivery. It is a REST-based API and utilizes standard HTTP response codes and authentication. The API has several endpoints to store and retrieve a patient's medical-tests data in JSON format.

## Authorization    
The API uses HTTP Basic Auth for authentication. The user must provide an API key as the basic auth username value. Use HTTPS to send all API requests. Calls made over plain HTTP or without proper authentication will fail. 
* **key**: &nbsp;&nbsp;&nbsp;&nbsp; key
* **value**: &nbsp;&nbsp;&nbsp;&nbsp; \<value>  
------------------------------  

## Core Features

The API has the following features:
 
### $\textcolor{green}{\textsf{GET}}$  &nbsp;&nbsp;&nbsp;&nbsp;   Zone data     

Rest API endpoint: &nbsp;&nbsp; `{{host}}/api/test/v2/get-zone/?latitude=29&longitude=56`    

A zone_id represents a customer zone where lab test facilities are available for patients. This API endpoint returns the zone_id for the given longitude and latitude if the area falls under the coverage of the lab.  

#### Request

##### Query Params    
|Params|Required|Format/Type|Example|Remark|   
---|---|---|---|---  
|longitude|Yes|-|56|-|  
|latitude|Yes|-|29|-|   
|key|Yes|-|key|-|  

#### Response 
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

**Note**: The zone_id is used in the **Time slot based on collection date and customer zone** endpoint to get the collection time slot details.
 

#### Error   
 
`400 Bad Request`   

Case | Message |
-- | ---- 
The address falls outside the coverage area | Area is not under geofencing 

------------------------------  


### $\textcolor{green}{\textsf{GET}}$  &nbsp;&nbsp;&nbsp;&nbsp;   Time slot details 

Rest API endpoint: &nbsp;&nbsp; `{{host}}/api/v1/booking/center_booking_slot_collection_date/?collection_date=2022-07-20&customer_zone=1`   

This API endpoint returns a list of available time slot details for the provided zone_id and collection date for sample collection.   

#### Request  

##### Query Params    
  
|Params|Required|Format/Type|Example|Remark|   
---|---|---|---|---   
|collection_date|Yes|YYYY-MM-DD|2022-07-20|-|   
|customer_zone|Yes|zone_id|1|zone_id can be fetched from 'Get zone data' API endpoint|   


#### Response
  
The following information will be returned:

- time_slots 
- slots_id 
- start_time
- end_time
- available_slots
- maximum number of booking slots available in the given zone, time slot, and date   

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

**Note:** Use start_time and end_time if you are unsure of what to use from time_slots.   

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

This API endpoint returns the package details list based on the packages selected by the partner.   

#### Request  

##### Query Params   

|Params|Required|Format/Type|Example|Remark|   
---|---|---|---|---   
|org_type|-|string|homedex|-|  

#### Response   

The following information will be returned:
   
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
      "slug": "medbud",
      "name": "medbud Package",
      "description": "medbud Package",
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

**Note:** Code parameter in results is used to create booking for a specific package.   

#### Error    
`400 Bad Request`   
Case | Message |
-- | ---- 
The API Key is invalid and doesn't match | Invalid key, please provide a valid key    

------------------------

### $\textcolor{green}{\textsf{GET}}$  &nbsp;&nbsp;&nbsp;&nbsp;   Coupon  

Rest API endpoint: &nbsp;&nbsp; `{{host}}/api/v1/coupon/center/partner-data/`   

This REST API endpoint is used to fetch coupon details using coupon code.
   

#### Response

The following information will be returned:
   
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
      "name": "medbud",
      "code": "medbud",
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

**Note:** Coupon_id is used to apply a discount on the total amount. It is used in the "create booking" REST API endpoint.   

#### Error    
`400 Bad Request`   
Case | Message |
--- | ---- 
The API Key is invalid and doesn't match | Invalid key, please provide a valid key    

------------------------

### $\textcolor{orange}{\textsf{POST}}$  &nbsp;&nbsp;&nbsp;&nbsp;   Create Booking    

Rest API endpoint: &nbsp;&nbsp; `{{host}}/api/v1/booking/open-data/`   

This API endpoint is used to create bookings.     

##### Query Params  

Params | Required | Format/Type| Example | Description
---|---|---|---|---
Booking_date | Yes | Date YYYY-MM-DD | 2022-02-07 | Do not enter a past date
Collection_date | Yes | Date YYYY-MM-DD | 2022-02-07 | Do not enter a past date
Collection_slot | Yes | Integer | 4 | Enter a valid collection slot from time slots list
Customer_name | Yes | String | some name | Max length: 200 
Customer_age | Yes | Integer | 30 | Valid age 
Customer_gender | Yes | String | Male | Valid Values - Male and Female
Customer_email | Yes | String | test@test.com | Valid Email id 
Customer_phonenumber | Yes | Integer | 1234567890 | A valid phone number has 10 digits
Customer_altphonenumber | Yes | Integer | 1234567899 | A valid phone number has 10 digits
Customer_whatsapppnumber | Yes | Integer | 1234567890 | A valid phone number has 10 digits
Customer_address | Yes | String | 140, ABC Road | max length: 200
Customer_landmark | Yes | String | Some landmark | max length: 200
Address_line2 | Yes | String | more address | max length: 200
Customer_areapincode | Yes | String | 123456 | A valid pincode has 6 digits
Customer_longitude | Yes | longitude | 77.37493
Customer_latitude | Yes | latitude | 28.11456
Customer_aadhar | No | Integer | 123456123456 | Aadhaar is a 12-digit number
Passport_number | No | String | 1234567b121 | Valid passport number
Is_credit | No | Boolean | true | True equals PREPAID, otherwise COD)
Client_refid | No | String | 12231 | max length: 20
Package_code | Yes | String | ["0po9"] | Comma separated Package ids
Coupon_applied | No | String | 123 | Coupon code [If any]
Designation | Yes | String | Mr | Max length: 10
D.O.B | Yes | Date YYYY-MM-DD | 1980-06-03 | -
Book_for | Yes | String | Self | Max length: 20
Additional_member | No | array | [] | -
Pincode | Yes | String | 123456 | -   


#### Request   

A post request for this API endpoint will look like:   
   
```json
{
    "booking_date": "2023-07-6",
    "collection_date": "2023-06-12",
    "collection_slot": 5,
    "customer_name": "cust name",
    "customer_age": 23,
    "customer_gender": "male",
    "customer_email": "test@test.com",
    "customer_phonenumber": "123456789",
    "customer_altphonenumber": "123456789",
    "customer_whatsapppnumber": "123456789",
    "customer_address": "cust add",
    "address_line2":"add 2",
    "customer_landmark": "cust landmark",
    "pincode": "50110",
    "customer_longitude": 77.37493,
    "customer_latitude": 28.627941,
    "customer_aadhar": "123456123456",
    "passport_number": "",
    "is_credit": true,
    "client_refid":"",
    "package_code": ["PL98"],
    "coupon_applied": 291,
    "designation": "Mr",
    "dob": "1999-01-01",
    "book_for": "self",
    "additional_member": [
              {
         "customerDesignation":"Mr",
         "customerName":"cust name",
         "customerAge":"23",
         "customerGender":"male",
         "customerPackage":["PL98"]
        }
    ]

}
```


#### Response
 
A successful response `201 CREATED` will look like: 
 
```json
{
  "pk": 9460,
  "booking_id": 9460,
  "booking_date": "2022-02-07",
  "collection_date": "2022-02-08",
  "collection_slot": 4,
  "customer_name": "cust",
  "customer_age": 23,
  "customer_gender": "male",
  "customer_email": "test@test.com",
  "customer_phonenumber": "123456789",
  "customer_altphonenumber": "123456789",
  "customer_whatsapppnumber": "123456789",
  "customer_aadhar": "123456123456",
  "customer_address": "cust add",
  "customer_landmark": "cust landmark",
  "customer_areapincode": 23,
  "is_credit": true,
  "packages": [
    {
      "id": 12410,
      "name": "Covid Recovery Package",
      "code": "RAD001",
      "discount": 67,
      "package_price": 4889,
      "offer_price": 1599,
      "addon_price": null,
      "packagetube": [],
      "tat_time": "24 HOURS",
      "package_city_prices": null,
      "is_addon": false,
      "description": "Covid IgG Antibody, CBC (24), LFT (12), KFT (10), CRP, Vitamin D, Urine R/M (21)",
      "tat_time_duration": "2 00:00:00"
    }
  ],
  "discounted_price": {
    "total_price_package": 3198,
    "counpon_discount": 150,
    "final_total_price": 3048,
    "lab_cost": 0
  },
  "lab": {},
  "booking_status": "pending",
  "pickup_date": null,
  "pickup_time": null,
  "pickup_receive_amount": null,
  "payment_source": null,
  "created_at": "2022-02-07T21:30:14.662072+05:30",
  "booking_source": 75,
  "pickup_status": "pending",
  "city": "Mumbai",
  "state": "Maharashtra",
  "additional_members": [
    {}],
 "report": null,
  "report_status": "none",
  "slot_time": {
    "id": 4,
    "slot": "10:00:00-10:30:00"
  },
  "dob": "1999-01-01",
  "passport_number": "",
  "coupon_applied": 291
}
```    

#### Error   
 
`400 Bad Request`    

Case | Message    
---|---
The API Key is invalid and doesn't match | Invalid key. Please provide a valid key.           
Collection_date is the past date from the current date | Past date entered.  
Collection_date format error | Use this format: YYYY-MM-DD           
Customer_email id is blank or not a valid email format | Please enter a valid email address             
Customer_name is blank | Please enter customer name             
Customer_age is blank | Please enter age             
DOB is blank | Please enter valid DOB 
DOB format error | Use this format: YYYY-MM-DD
Collection_slot | This field cannot be null. Incorrect type.             
Address_line | This field may not be blank             
Address_line2 | This field may not be blank             
Customer_landmark | This field may not be blank.             
Coupon_applied | Incorrect type. Expected pk value.             
Same day booking for the same mobile number | A booking is already done with this number for the same collection date.    


### $\textcolor{orange}{\textsf{POST}}$  &nbsp;&nbsp;&nbsp;&nbsp;   Add a family member using booking ID    

Rest API endpoint: &nbsp;&nbsp; `{{host}}/api/v1/booking/open-additional_booking/17744/`   

This API endpoint is used to add family members on the basis of booking id prior to the assignment of a lab test and booking availability status in the time slots. If a lab test is already assigned to the order id, other family members cannot be added via this method.      

##### Query Params   

Params | Required | Format/Type | Example | Remark 
---|---|---|---|---                      
Designation | Yes | String | Mr | max length: 20                  
Customer_name | Yes | String | cust name | max length: 200                 
Customer_gender | Yes | String | male | Valid values - Male & Female                  
Collection_slot | Yes | Integer | 22 | Enter valid collection slot from time slots list                  
DOB | Yes | Date YYYY-MM-DD | 1999-01-01 | -                 
Packages | Yes | String | ["MI017"] | Comma separated package ids                  
Passport_number | No | String | 123456d12345 | Valid passport number                  
Customer_aadhar | No | Integer | 123456123456 | Aadhaar is a 12-digit number                  
Customer_age | No | Integer | 30 | Valid age                  
Client_refid_additional | No | String | 12321 | Max length: 20      


#### Request   

A post request for this API endpoint will look like:   
   
```json
{
    "customer_aadhar": "122456123456",
    "customer_age": "23",
    "customer_gender": "male",
    "customer_name": "cust name",
    "designation":"Mr.",
    "collection_slot": 2,
    "dob": "2021-12-14",
    "client_refid_additional" : "",
    "package_code": ["0po9"],
    "passport_number":"123ed3"
}
```

#### Response 

A successful response `200 OK` will look like:  

```json
{
  "id": 1558,
  "packages": [
    {
      "id": 12410,
      "name": "Covid Recovery Package",
      "code": "RAD001",
      "discount": 67,
      "package_price": 4889,
      "offer_price": 1599,
      "addon_price": null,
      "packagetube": [],
      "tat_time": "24 HOURS",
      "package_city_prices": null,
      "is_addon": false,
      "description": "Covid IgG Antibody, CBC (24), LFT (12), KFT (10), CRP, Vitamin D, Urine R/M (21)",
      "tat_time_duration": "2 00:00:00",
      "package_center_prices": null,
      "package_center_address_prices": null
    }
  ],
  "collection_slot": {
    "id": 22,
    "slot": "04:30:00-05:00:00"
  },
  "gene_info": null,
  "created_at": "2022-02-08T00:10:15.349496+05:30",
  "updated_at": "2022-02-08T00:10:16.621422+05:30",
  "designation": null,
  "booking_status": "pending",
  "customer_name": "cust name",
  "customer_age": 23,
  "customer_gender": "male",
  "customer_aadhar": "123456123456",
  "lab_verification_remark": null,
  "pickup_status": "pending",
  "pickup_date": null,
  "pickup_time": null,
  "lab_incentive": null,
  "lab_convenience": null,
  "report_status": "none",
  "customer_longitude": null,
  "customer_latitude": null,
  "bill_id": null,
  "patientId": null,
  "is_active": true,
  "is_rescheduled": false,
  "is_sample_registration": false,
  "is_report_sms_send": false,
  "is_sync": false,
  "report_verification_status": "pending",
  "hold_booking_remarks": "none",
  "dob": "2021-12-14",
  "passport_number": null,
  "user_detailsid": null,
  "addon_required": false,
  "alloted_time": null,
  "remarks": null,
  "additional_collection_slot": null,
  "qrcode": [],
  "booking_report": [],
  "resampling_tubes": [],
  "resample_tube": []
}
```    

------------------------

### $\textcolor{orange}{\textsf{PUT}}$  &nbsp;&nbsp;&nbsp;&nbsp;   Update a booking using booking ID    

Rest API endpoint: &nbsp;&nbsp; `{{host}}/api/v1/booking/open-data/`   

This API endpoint is used to update booking data before the lab is assigned. If the lab is already assigned, you cannot update any records.    

#### Request  

##### Query Params    

Params | Required | Format/Type | Example | Remark    
---|---|---|---|---                    
Collection_date | No | Date YYYY-MM-DD | 2022-02-07 | If booking_status is rescheduled, then it is mandatory. Do not enter a past date.                   
Collection_slot | No | - | 4 | If booking_status is rescheduled, then it is mandatory. Enter a valid collection slot from time slots list                  
Customer_name | No | String | cust name | Max length: 200                  
Customer_age | No | Integer | 30 | Enter a valid age                  
Customer_gender | No | String | Male | Valid values - Male & Female                  
Customer_email | No | String | test@test.com | Valid email id          
Customer_phonenumber | No | Integer | 1234567890 | A valid phone number has 10 digits                  
Customer_altphonenumber | No | Integer | 1234567890 | A valid phone number has 10 digits                  
Customer_whatsapppnumber | No | Integer | 1234567899 | A valid phone number has 10 digits                  
Customer_address | No | String | cust add | Max length: 200                 
Customer_landmark | No | String | landmark | Max length: 200                  
Address_line2 | No | String | add2 | Max length: 200                  
Customer_areapincode | No | String  | 123456 | A valid pincode has 6 digits                  
Customer_longitude | No | longitude | 77.37493                  
Customer_aadhar | No | Integer | 123456123456 | Aadhaar is a 12-digit number                  
Passport_number | No | String | 123456x121 | Valid passport number                  
Is_credit | No | Boolean | true | True means Prepaid otherwise COD                  
Client_refid | No | String | 123456 | max length: 20                  
Package_code | No | String | ["MI017"] | Comma package ids                  
Designation | No | String | Mr | Max length: 10                  
Booking_status | No | String | cancelled, rescheduled | max length: 20


A post request for this API endpoint will look like:  

```json
{
    "booking_date": "2022-07-08",
    "collection_date": "2022-07-09",
    "collection_slot": "2",
    "booking_status": "rescheduled"
}
,,,


#### Response

This API endpoint does not return any response body. 


