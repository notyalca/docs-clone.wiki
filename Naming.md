## URL Segments
URL segments (slash-separated pieces of a URL) **must** be pluralized and spinal-case.

Example: `cities/{city_id}/pizza-parties?invite_only=false`  
 * `cities` and `pizza-parties` are URL segments

_Note: There is currently a debate between using spinal-case and snake_case for URL segments. Join the discussion!_

##URL Parameters and Query Parameters
URL parameters (variables inside the URL path) and query parameters **must** all use snake_case.

Example: `cities/{city_id}/pizza-parties?invite_only=false`  
 * `city_id` is a URL parameter
 * `invite_only` is a query parameter

## JSON-API Types
Types for [JSON-API resource objects](http://jsonapi.org/format/#document-resource-object-identification) **must** match the naming rules for URL segments. As such, they must be pluralized and spinal-case.

Example: `pizza-parties` in the payload below:
```json
{
  "data": {
    "id": "12345",
    "type": "pizza-parties",
    "attributes": {}
  }
}
```

## JSON Payload Keys
Keys in a JSON payload must be snake_case.

Example: `pizza_party_title` and `pizza_types` in the payload below

```json
{
  "pizza_party_title": "Big Pizza Party",
  "pizza_types": [
    "Vegetarian", "ComboPlatter"
  ]
}
```

## Custom Headers

Headers **must** be hyphenated.  
Headers **must** be treated as case-insensitive (`Content-Type` is the same header as `content-type`).  
Headers **should** be documented as Hyphenated-Pascal-Case.

Examples:  
`X-Shutterstock-App`  
`Content-Type`  
`Accept`  

_add section for naming custom shutterstock headers, as well as descriptions of existing custom headers_