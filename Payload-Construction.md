Unity payloads must be constructed according to the [JSON API Specification](http://jsonapi.org/format/), using the same **must**, **should**, and **may** terminology (except where otherwise specified in this documentation, like in the [Unity Naming Guide](https://github.shuttercorp.net/api-team/unity-docs/wiki/Naming)).

_talk about the request side of things_

_talk about minimal set of fields - easier to add than remove, only fields that belong to this resource_

Example payload:

`/pizza_parties/h234lk987df987hj23jh?include=organizer`
```json
{
  "data": [
    {
      "id": "h234lk987df987hj23jh",
      "type": "pizza_parties",
      "attributes": {
        "location": "right where you stand",
        "pizza_toppings_available": [
          "cheese",
          "mushrooms"
        ]
      }
    }
  ],
  "relationships": {
    "organizer": {
      "data": {
        "id": 123,
        "type": "users"
      }
    }
  },
  "included": [
    {
      "id": "123",
      "type": "users",
      "attributes": {
        "name": "Doc Brown"
      }
    }
  ]
}
```

### Data
This is the main section. It contains the information about the requested resource. Everything in `data.attributes` belongs to (owned by) this object.

### Relationships
This section contains foreign keys to other related resources. In this case, there is an "organizer" of type "users" that is related to this pizza_party.

### Included
This section contains the data for the related objects IF the client as asked for the data via the `include` query parameter.