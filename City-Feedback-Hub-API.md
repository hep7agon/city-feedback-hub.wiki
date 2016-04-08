## City Feedback Hub API

Open311

Statistics

### Open311 Implementation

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
- `id`: internal City Feedback Hub id of the request


