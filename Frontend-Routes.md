# User-facing routes
 
## `/log-in`
Log-in page
 
This page displays a Login form
 
* `GET /log-in`
 
* `POST /log-in`
 
## `/sign-up`
Sign-up page
 
This page displays a Signup form
 
* `GET /sign-up`
 
* `POST /sign-up`
 
 
 
 
## `/`
 
A logged in user may browse games, navigate to a specific game page. Users can’t edit or delete games from our website
 
* `GET /games`
 
* `GET /games/:id`
 
 
 
## `/games`
 A logged in user may get/post a review and update/delete one of their own reviews, removing it from The list of visible reviews.
 
* `GET /games/:id`
 
* `POST /games/:id/reviews`
 
* `POST /reviews/:reviewId/edit`
 
* `POST /reviews/:reviewId/delete`
 
 
 
## `/shelves`
A logged in user can view, add-to, edit, or delete to/from their personal Shelves with visible confirmation.
 
* `GET /shelves`
 
* `GET /shelves/:shelfId`

* `POST /shelves`
 
* `POST /shelves/:shelfId/edit`
 
* `POST /shelves/:shelfId/delete`