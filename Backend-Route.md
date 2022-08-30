# Backend Route

## HTML
* `GET /` - `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users/:id` - current user's show page - contains booking show, update, and delete 
* `POST /api/users` - signup page

### session
* `POST /api/session` - login page
* `DELETE /api/session` - logout

### campgrounds
* `GET /api/campgrounds` - campground index
* `GET /api/campground/:id` - campground show page - contains review form and index

### bookings
* `GET /api/bookings` - booking index
* `POST /api/bookings` - book a campground
* `PATCH /api/bookings/:id` - edit a booking
* `DELETE /api/bookings/:id` - delete a booking

### reviews
* `POST /api/review` - create a review

