# Backend Routes
***
## HTML
* GET / StaticPagesController#root
## API Endpoints
`users`
* `GET /api/users/:id` - returns the user information from a booking/ campsite
* `POST /api/users` - sign up
* `PATCH /api/users` - update user information

`session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

`bookings`
* `GET api/bookings/:bookingId` - returns the booking information
* `POST api/bookings` - Create a booking
* `PATCH api/bookings/:bookingId` - Update the booking
* `DELETE api/bookings/:bookingId` - Cancel a booking 

`campsites`
* `GET api/campsites` - return all campsites based on the filter result 
* `GET api/campsites/:campsiteId` - return specific campsite 


