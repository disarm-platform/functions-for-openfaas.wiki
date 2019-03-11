Users would expect to handle JSON more like this:

`[{"lat": 11, "lng": 12, "value": 13},{"lat": 21, "lng": 22, "value": 23}]`

and less like 

`{"lat": [11, 21], "lng": [12, 22], "value": [13, 23]}`

For former treats them more like individual records, while the second is ready for consumption in a model, but not for handling by users.