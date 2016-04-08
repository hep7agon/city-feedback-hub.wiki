### Statistics API

#### Show statistics for specific service

`GET http://feedback.hel.ninja/api/v1/statistics/services/:service_code`

**Request example:**

`GET http://feedback.hel.ninja/api/v1/statistics/services/171`

**Response example:**
```javascript
{  
   "service_code":171,
   "service_name":"Katujen kunto",
   "avg_sec":6178411,
   "total":1942,
   "median_sec":384602,
   "closed":1942
}
```

#### Show statistics for all services

`GET http://feedback.hel.ninja/api/v1/statistics/services/`

**Response example:**
```javascript
[  
   {  
      "service_code":171,
      "service_name":"Katujen kunto",
      "avg_sec":6178411,
      "total":1942,
      "median_sec":384602,
      "closed":1942
   },
   {  
      "service_code":180,
      "service_name":"Muu korjattava asia",
      "avg_sec":2652592,
      "total":1084,
      "median_sec":281215,
      "closed":1079
   }
]
```


#### Show statistics for all agencies

`GET http://feedback.hel.ninja/api/v1/statistics/agencies`

#### Show statistics for specific agency

`GET http://feedback.hel.ninja/api/v1/statistics/agencies/:agency_responsible`
