# TestTask Open Charge Map API

A Postman collection for testing the Open Charge Map API.

## Requests

**Poi** Retrieves charging station data.  
**Referencedata** – returns lookup data (connection types, countries, operators, etc.).

## Setup

1. Set Collection variable base_url to `https://api.openchargemap.io/v3/`
    
2. Make sure the environment is selected before sending any requests.
    
3. The API key is already included in the request params.
    

## Running the tests

You can run requests individually or use the **Collection Runner** to run everything at once.

Each request has a set of tests that check:

- Status code and response time
    
- Response structure and required fields
    

Poi request also has a set of tests that validate Business logic (distance, country codes, maxresult limits)

To run the full suite: open the collection, click **Run**, then **Run TestTask**.