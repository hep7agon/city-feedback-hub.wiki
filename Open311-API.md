### Open311 API

City Feedback Hub Open311 implementation is based on the specification: http://dev.hel.fi/apis/open311/.
But there are both limitations and additions.

#### Limitations:
* current version supports only json format
* service list is available only in Finnish
* if datetime related parameters are not provided (start_date, end_date, updated_before, updated_after) by default API returns no more than 200 requests (which is also not documented feature of Helsinki API)

#### Additions:
* request data contains internal system id of the request
* request title is included in general response and not only in extended_attributes

##### API contains additional filtration parameters for request list:

- `search`: case insensitive substring search within title, description, address_string and agency_responsible fields
- `agency_responsible`: case insensitive search for the requests with exact the same agency_responsible field
- `order_by`: ordering by passed field. For example, 'order_by=distance' - ascending ordering by distance, 'order_by=-distance' - descending ordering by distance attribute of request info.

##### Request data contains additional fields:

- `distance`: distance in meters from current request to location with passed latitude and longitude
- `vote_counter`: number of votes for this request
- `id`: internal City Feedback Hub id of the request

**Getting feedbacks request example:**

`GET http://feedback.hel.ninja/api/v1/requests.json/?&start_date=2015-04-08T21:34:32.865Z&end_date=2016-04-08T21:34:32.867Z&lat=60.218300&long=24.891209&radius=1000&status=open&order_by=distance`

**Response example:**

`Content-Type: application/json`

```javascript
[
   {
      "service_request_id":"4ffj79pgmrhpo6cc2ja4",
      "media_url":"https://asiointi.hel.fi/palautews/rest/v1/attachment/15upvo85vmegjfhcj2s3.jpg",
      "requested_datetime":"2015-05-27T19:30:15Z",
      "title":"Pyörätien merkki puuttuu",
      "status_notes":"Hei!\n\nHelsingin kaupungin liikenteelliset ratkaisut suunnitellaan kaupunkisuunnitteluviraston liikennesuunnittelussa, joten palautteenne on välitetty heille.\n\nTerveisin\nRakennusviraston asiakaspalvelu\nPL 1508, 00099 Helsingin kaupunki\nPohjoinen Makasiinikatu 9\np. +358931039000\nwww.hkr.hel.fi\n\n",
      "agency_responsible":"Kaupunkisuunnitteluvirasto",
      "id":4789,
      "vote_counter":0,
      "service_name":"Traffic signs",
      "updated_datetime":"2016-01-05T07:52:51Z",
      "service_code":"198",
      "expected_datetime":"2015-06-01T10:30:42Z",
      "distance":113,
      "service_notice":"",
      "address":"Eliel Saarisen tie, 00320 Helsinki, Suomi",
      "lat":60.2190685,
      "long":24.8925504,
      "status":"open",
      "description":"Keskustasta Haagaan, osa 15/20. Tässä risteyksessä ei ole mihinkään kolmesta suunnasta osoitettu pyörätietä liikennemerkillä."
   },
   {
      "service_request_id":"3qo0r2mf70lq605jtrg9",
      "media_url":"https://asiointi.hel.fi/palautews/rest/v1/attachment/irrj1vrio603ie4p96kk.jpg",
      "requested_datetime":"2015-05-27T19:30:10Z",
      "title":"Onko pyörätietä?",
      "status_notes":"Hei,\n\nKiitos ilmoituksestanne. \n\nOlemme välittäneet korjauspyynnön alueen katujen kunnossapitoon.\nTerveisin\nRakennusviraston asiakaspalvelu\nPL 1508, 00099 Helsingin kaupunki\nPohjoinen Makasiinikatu 9\np. +358931039000\nwww.hkr.hel.fi\n\nHälsningar\nByggnadskontorets kundtjänst\nPB 1508, 00099 Helsingfors stad\nNorra Magasinsgatan 9\ntel. +358931039000\nwww.hkr.hel.fi <http://www.hkr.hel.fi></http:> \n\nBest regards\nCity of Helsinki\nPublic works department (PWD)",
      "agency_responsible":"Rakennusvirasto",
      "id":4787,
      "vote_counter":0,
      "service_name":"Traffic signs",
      "updated_datetime":"2015-10-08T04:20:03Z",
      "service_code":"198",
      "expected_datetime":"2015-06-01T10:30:37Z",
      "distance":342,
      "service_notice":"",
      "address":"Eliel Saarisen tie, 00320 Helsinki, Suomi",
      "lat":60.2155736,
      "long":24.8883228,
      "status":"open",
      "description":"Keskustasta Haagaan, osa 13/20. Mikäli tästä tulee pyörällä Eliel Saarisen tien yli itäpuolelle, niin saako tästä kääntyä pyörällä etelään? Pohjoiseen on yhdistetyn pyörätien merkki, mutta etelään ei. Selkeyden vuoksi joko jalkakäytävän tai puuttuva yhdistetyn pyörätien ja jalkakäytävän merkki pyydetään asentamaan."
   },
   {
      "service_request_id":"2ce0dgqb6cqveltusa5k",
      "media_url":"https://asiointi.hel.fi/palautews/rest/v1/attachment/3fgecmmuslb50muoap44.jpg",
      "requested_datetime":"2015-05-27T19:30:06Z",
      "title":"Pyörätien merkki puuttuu",
      "status_notes":"Hei!\n\nHelsingin kaupungin liikenteelliset ratkaisut suunnitellaan kaupunkisuunnitteluviraston liikennesuunnittelussa, joten palautteenne on välitetty heille.\n\nTerveisin\nRakennusviraston asiakaspalvelu\nPL 1508, 00099 Helsingin kaupunki\nPohjoinen Makasiinikatu 9\np. +358931039000\nwww.hkr.hel.fi\n\n",
      "agency_responsible":"Kaupunkisuunnitteluvirasto",
      "id":4785,
      "vote_counter":0,
      "service_name":"Traffic signs",
      "updated_datetime":"2016-01-05T07:52:52Z",
      "service_code":"198",
      "expected_datetime":"2015-06-01T10:30:33Z",
      "distance":696,
      "service_notice":"",
      "address":"Vihdintie, 00350 Helsinki, Suomi",
      "lat":60.2128065,
      "long":24.8851396,
      "status":"open",
      "description":"Keskustasta Haagaan, osa 11/20. Pyörätien merkki puuttuu risteyksestä kohti itää. Pelkkä maalaus ei ole lainvoimainen eikä näy talvella."
   }
]
```
