# API-Routes
This web application will allow users to search for local barber shop information and the schedule an appointment.
## A user will be able to login from the log in page
This page will display the login form
 * GET /login
 * POST /login
## A user will be able to sign up for an account
 * GET /signup
 * POST /signup
## A logged in user will directed to a home page.
 * GET /
## A logged in user will be able to access their user dashboard.
 * GET /users/<int:id>

## A logged in user will have access to a list available barber shops for their chosen city.
 * GET /barbershops/<string:city>

## A logged in user will be able to see their profile pics and profile information.
 * GET /users/<int:id>/profile

## A logged in user will be access an individual barber shop
 *  GET /barbershops/<int:id>

## A logged in user will be able to access the appointment sign-up form and submit a reservation for an appointment.
 * GET /cities/<int:id>/shops/<int:id>/appointment-form
 * POST /cities/<int:id>/shops/<int:id>/appointment-form

## A logged in user is able to view their reservations on the user dashboard screen.
 * GET /users/<int:id>/appointments/<int:appointmentId>

## A logged in user can leave a review for their barber.
 * GET /users/<int:id>/reviews
 * POST /users/<int:id>/reviews
