# Frontend Routes

Our components are organized as follows:
* Root
  * App
    * NavBar
    * (main component)
    * Footer

The following routes, defined in App, will render components between NavBar and Footer.

* /
  * Splash

* /login
  * SessionForm

* /signup
  * SignupForm

* /users/edit
  * EditProfileComponent

* /users/dashboard
  * JoinedEventsComponent
    * EventComponent
  * HostedEventsComponent
    * EventComponent

* /events
  * EventIndex
    * EventComponent

* /events/new
  * EventCreateForm

* /events/:event_id/edit
  * EventEditForm
