## API Version 1.1

### General Response Structure 
All responses are in JSON format and contain either `data` or `error`. Successful responses will return a data field containing the requested information.

### Request URLs
Please note that **all requests must contain `api_token` as a parameter**

|Method|url|Description|params|Return|
|------|---|-----------|------|------|
|GET|`/api/v1/observations/`|Lists all observations for the authenticated user|`-`|`JSON Array` array of `Observation`|
|GET|`/api/v1/observation/:id`|Gets a specific record that belongs to the authenticated user|`Integer` id: Observation ID|`JSON` `Observation`|
|POST|`/api/v1/observations`|Create a new observation record belonging to the authenticated user|`Observation` Observation|`Integer` Newly created observation id|
|PUT|`/api/v1/observation/:id`|Update an existing observation record for the authenticated used|<ul><li>`Integer` observation id in the url</li><li>`Observation`</li></ul>|`String` success message|
|DELETE|`/api/v1/observation/:id`|Delete an existing record that belongs to the authenticated user|`-`|`string` Success message|

#### Data Types
|name|description|
|----|-----------|
|Observation|<ul><li>observation_id: `Integer` Observation ID</li><li>observation_category: `String` Observation category name</li><li>meta_data: `JSON` Associated meta data</li><li>location: `Location` Location information</li><li>images: `JSON` array of urls to images</li><li>date: `DateTime` Date observation was recorded by the app in this format `m-d-Y H:i:s`. Find PHP DateTime format docs for more info</li><li>is_private: `Boolean` whether the record is marked as private</li></ul>|
|Location|<ul><li>latitude: `Double` Location latitude</li><li>longitude: `Double` Location longitude</li><li>accuracy: `float` Location coordinates accuracy</li></ul>|