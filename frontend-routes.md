# Frontend Routes

Our components are organized as follows:
* `Root`
  * `App`
    * `NavBar` - events, hosting, dashboard, sign in & sign up / signout
    * (main component)
    * `Footer` - about, terms of service, privacy policy, etc...

The following routes, defined in App, will render components between NavBar and Footer.

* `/`
  * `Splash`

* `/login`
  * `SessionForm` - login form

* `/signup`
  * `UserForm` - users signup form page

* `/users/:userId`
    * `UserProfileComponent` - users profile page

* `/users/:userId/edit`
  * `UserForm` - users edit profile form page

* `/users/dashboard` - dashboard page to show user's joined and hosted events
  * `JoinedEventsIndexComponent` - joined events component
    * `EventComponent`
  * `HostedEventsIndexComponent` - hosted events component
    * `EventComponent`

* `/events`
  * `EventIndexComponent` - all events index
    * `EventComponent`

* `/events/new` - event create form
  * `EventForm`

* `/events/:event_id/edit` -  event edit form
  * `EventForm`

Note: `UserForm` form used to create and update user. `EventComponent` is the component which includes events information. `EventForm` from used to update and create event.
