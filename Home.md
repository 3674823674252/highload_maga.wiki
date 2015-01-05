Loc service
=============

API:

/loc/get/[ userid ] 

- retrieves location for this user id

- returns { "lon": [ longitude ], "lat": [ latitude ] } if the record is present in redis, { "status" : 404 } if it is not, { "status": 500 } otherwise

/loc/put - POST request with body:

- { "user": [ userid ], "lon": [ longitude ], "lat": [ latitude ] }

- returns { "status": 200 } for correctly processed requests, { "status" : 500 } otherwise

- puts location for this user id into redis

/loc/del - POST request with body

- { "user": [ userid ] }

- returns { "status": 200 } for correctly processed requests, { "status" : 500 } otherwise

- deletes location associated with this user id from redis