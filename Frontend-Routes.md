# Frontend User-facing routes
##/login
**Login page**
This page will display the login form
 * GET /api/login
 * POST /api/login

## /signup
**Sign up page**
This page displays the sign up for
 * GET /api/signup
 * POST /api/signup 

## /
This page shows the homepage and a logged in user will be able to access the user dashboard where they can set there dashboard to a desired city causing the page to render a list of the available barber shops for that city. User will then be able to select a barber shop. Logged in users can leave their barber a review
 * GET /
 * GET /api/users/:id
 * GET /api/cities/:id/shops/:id
 * GET /api/cities/:id/shops
 * GET /api/user/:id>/reviews
 * POST /api/user/<:id>/reviews
 * GET /api/user/:id/reviews/:id
 * GET api/user/:id/appointments/:id


## /appointment-form
This page displays the reservation form for setting an appointment users will be able to submit an appointment.
 * GET /api/cities/:id/shops/:id/appointment-form
 * POST /api/cities/:id/shops/:id/appointment-form